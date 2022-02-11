### 1. 이미지 파일 처리 문제
개발 초기에는 애플리케이션 서버인 EC2에 이미지 파일을 저장 후 해당 경로를 DB에 저장했다.
그 결과, 이미지 파일은 용량이 커서 서버에 부담이 되었고 불필요한 Auto Scaling 또는 Load Balancing 작업을 야기했다.
그래서 이미지 파일 저장을 위한 별도의 서버를 구성하기로 하였고, 파일 저장에 최적화된 AWS S3 버킷에 저장하였다.
그 후, 기존 사진이 S3 서버에 남아있어 불필요하게 용량을 차지하는 문제를 인지하였다. 이를 해결하기 위해 업로드 시 S3의 기존 파일을 삭제하여 불필요한 이미지를 최소화하였다.

자료) 이미지 삭제 로직

![이미지 삭제 로직](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3b01dc03-c68e-4964-9c0b-bee9bd96e3f9/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-02-06_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.26.04.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220205T172626Z&X-Amz-Expires=86400&X-Amz-Signature=ad59cf810cdac8b7dce3b72b68350fa82ecbe7f441905b5af64d741da653b216&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-02-06%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25202.26.04.png%22&x-id=GetObject)

### 2. 보안적인 부분에 대한 이슈 및 해결
실전프로젝트를 진행하면서 서버 보안에 대해서 많은 고민을 하였습니다.
그 중 브라우저에 대한 보안과 내부서버의 접근에 대한 두 가지의 보안문제를 해결하기 위해 노력했습니다.
HTTP 프로토콜은 서버에서 브라우저로 데이터를 전송할 때 데이터가 암호화되지 않아 데이터를 쉽게 도난당할 수 있는 보안적인 이슈가 있을 것이라 생각했습니다.
또한 내부 어플리케이션 서버 정보가 외부에 노출될 수도 있을 문제에 대해서도 생각했습니다.
첫번째로 AWS ELB를 활용해서 HTTPS 적용하여 데이터의 보안 문제를 해결하였습니다.
두번째로 Nginx로 리버스 프록시 서버를 둠으로 내부 서버 접근에 대한 보안에 안정성을 높혔습니다.

자료) nginx.conf 설정

![Nginx img3](https://user-images.githubusercontent.com/89950049/152673700-3efb9c1a-c6d7-46ae-81c0-7d6cde480884.png)

### 3. 악의적인 외부 트래픽 차단
limit_req_zone $binary_remote_addr zone=name:10m rate=100r/s;(10m : 160,000 ip주소 저장가능, 100r/s : 초당 100 request)
![nginx limit req](https://user-images.githubusercontent.com/93527060/153523365-ebff3cb1-b976-4a08-a1a6-1b0d122c8e4f.JPG)


