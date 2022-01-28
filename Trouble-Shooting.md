본 프로젝트(Admin)는 백엔드 개발자 셋이 프론트와 백을 모두 구현하였으며, 프로젝트 과정에서 직면한 이슈와 해결책을 담았습니다.
<br><br>

## 1) 서버의 MongoDB 접속 에러
<p align="center">
<img width="400" src="https://user-images.githubusercontent.com/62778563/151318759-7cad0fd5-5c28-4058-899a-5f5922de46f8.png"> <br>
</p>

본 프로젝트를 진행하는 과정에서 서버의 MongoDB에 접속이 불가능했던 이슈가 있었다. <br>
이미 서버의 DB에는 약 400여 개의 데이터가 있었고 잠시 후 서버의 DB뿐만 아니라 서버 자체에도 부하가 생겼다. 
때문에 인스턴스를 종료하고 다시 시작했으며, DB의 데이터도 모두 수기로 채웠다. 
당시에는 서버 문제에 대한 검증을 제대로 못하고, mongod 재시작 및 mongod.conf에 대한 재확인만 하였다. MongoDB 내부 파일로 접근해서 복원하는 방법을 생각하지 못했으나 추후 멘토링을 통해 인지하게 되었다. 이후 3일마다 데이터를 JSON으로 저장하는 등의 대처를 했고, 보다 확실하게 AWS 를 통해 DB를 관리하고자 했다. <br><br>
MongoDB 설계의 핵심은 확장성과 분산 배포인데, 이를 위해 MongoDB에서는 MongoDB Atlas를 통해 멀티클라우드 데이터베이스 클러스터링 솔루션을 제공하고 있다. MongoDB Atlas를 도입하면서 DB의 안정성 뿐만 아니라 모니터링까지 가능하도록 개선하였다.

<br><br>
## 2) formData의 타입 변환 이슈
상단에 언급한 대로 본 프로젝트는 백엔드 개발자 3인이 진행하였기 때문에 프론트도 함께 구현해야 했다. <br>
관리자가 상품을 등록할 때 이미지 파일과 다른 데이터 형식들이 함께 전송되어야 하는데, 이를 위해 Ajax를 통신하고 formData 객체를 사용하여 전송하려고 했다.
주로 Json 구조로 키-값 데이터를 전송하기 때문에 Ajax로 form(form tag) 전송을 할 일이 거의 없다. 하지만 form의 경우 페이지 전체가 리로드 되는 상황이 발생한다. 따라서 관리자 페이지의 경우 페이지의 정적 파일과 연산이 한 서버에서 이루어지기 때문에, 페이지 전체가 리로드 되야하는 form보다는 비동기방식인 ajax가 서버부하 측면에서 낫다고 판단하여 이와 같은 방식을 적용했다.
 <br><br>
우리가 간과했던 것은 formData 객체 생성 후 append 메서드로 키-값 형식에 맞게 추가했는데, 이와 같이 진행할 경우 값이 자동으로 문자열 변환된다는 것이었다.
'숫자를 넣어도 문자열로 변환되고, 객체를 넣으면 무시되고, 우리 DB 중 일부 타입에 맞춰 배열로 넣었으나 콤마로 구분한 문자열이 되었다.'
이를 해결하기 위해 Front에서는 formData 중 배열로 들어가야 하는 부분을 JSON.stringify를 통해 String으로 변환하였다.
Server에서는 JSON.stringify 처리된 부분을 JSON.parse를 통해 다시 배열로 변환하여 해결하였다.

자료 1) Array Type의 Schema
<p align="center">
<img width="200" src="https://user-images.githubusercontent.com/62778563/151319198-86dca9f4-0d42-4f40-988a-96a61295f16e.png">  
</p>

<br>

자료 2) Front에서의 타입변환 처리

<p align="center">
<img width="400" src="https://user-images.githubusercontent.com/62778563/151319200-41c33384-10dd-4247-8297-88e7257c38e7.png"> 
</p>
<br>

자료 3) Server에서의 타입변환 처리
<p align="center">
<img width="400" src="https://user-images.githubusercontent.com/62778563/151319193-1f65bea3-b45e-4278-a7f4-7c8cbe8203c9.png"> 
</p>
<br><br>

## 3) Jenkins 도입시 발생한 메모리 이슈

프로젝트를 개발하면서 서버에 배포를 하는데 매번 서버를 종료하고, 개발된 프로젝트를 올려서 실행시키고를 반복했는데 너무 불편했다. 생산성이 떨어진다 생각되어 자동배포의 필요성을 느꼈고, CI/CD 툴을 찾다가 github action과 jenkins를 찾았다. 둘중에 jenkins를 현업에서 많이 쓴다고 하여 이를 프로젝트에 적용하기로 했다.

처음에 jenkins 설정을 세팅하고 빌드를 했는데, jenkins 서버 ec2 터미널이 멈추고, 아무것도 되지 않았다. 이유를 찾지 못하고 뭔가 잘못했을까 싶어 인스턴스 종료 후 설치부터 설정까지 다시하기를 계속 반복하다가 우연히 aws의 인스턴스 모니터링 cpu 사용량을 보게 되었는데 90%이상인 것을 확인 할 수 있었다.

자료 1) EC2 cpu 사용률
<p align="center">
<img src="https://user-images.githubusercontent.com/86252835/151306180-2e003117-a189-4101-b5b6-8c8e79b4e86a.png"> <br>
</p>

이유는 메모리 부족이었다. Jenkins를 설정한 서버는 EC2 프리티어 서버라서 제공되는 사양 중 램이 1GB인데, 가용메모리가 부족하여 생긴 문제였다.

자료 2) EC2 프리티어 사양
<p align="center">
<img src="https://user-images.githubusercontent.com/86252835/151306291-61b333e6-00c9-40c4-bce0-5b98b15d2349.JPG"> <br>
</p>

해결 할 방법을 강구하던 도중 “swap” 이라는 기술을 알게 되었고 이를 도입하기로 했다. swap이란 RAM이 부족한 경우 HDD의 공간을 가상메모리로 전환시켜 RAM처럼 활용하도록 하는 기술을 의미한다. linux에서는 RAM 용량이 가득 차서 더 이상 활용할 공간이 없을 때 swap 공간에 데이터를 기록해서 RAM 사양을 키운듯한 효과를 낼 수 있다. 적용방법을 간략히 나타내면 다음과 같다.
1.	스왑 공간 크기 계산
2.	하드 디스크에 스왑곤간으로 파티션 생성
3.	스왑 영역을 설정

적용시 유의할 점은 SWAP 공간은 무한정 설정할 수 있는 것이 아니라, RAM 용량의 2배 정도여야 하며 최소 32MB 이상, 최대 2048MB를 넘으면 안 된다는 것이다. 

자료 3) 스왑공간 설정 (aws 권장 swap 공간 참조)
<p align="center">
<img src="https://user-images.githubusercontent.com/86252835/151306443-7d85ad51-6908-41d9-888e-50a0ee7a4bdd.JPG"> <br>
</p>
앞서 보았듯 EC2 프리티어의 기본적인 램 제공은 1GB기 때문에 2GB로 swap 공간을 설정했고, 메모리 부족 문제가 해결되어 정상적으로 CI/CD 배포 환경을 갖출 수 있었다.

자료4) 스왑 기술 도입 후 메모리 영역
<p align="center">
<img src="https://user-images.githubusercontent.com/86252835/151306496-409498dc-9e4b-49f7-8d94-9b78cef21967.png"> <br>
</p>

