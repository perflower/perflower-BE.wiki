### 1. 이미지 파일 처리 문제
개발 초기에는 애플리케이션 서버인 EC2에 이미지 파일을 저장 후 해당 경로를 DB에 저장했다.
그 결과, 이미지 파일은 용량이 커서 서버에 부담이 되었고 불필요한 Auto Scaling 또는 Load Balancing 작업을 해야 될 수도 있었다.
그래서 이미지 파일 저장을 위한 별도의 서버를 구성하기로 정하였다. 이미지 파일(프로필 사진) 업로드 시 파일 저장에 최적화된 AWS S3 버킷에 저장 후 해당 경로만 서버 DB에 저장하였다.
그 후, 기존 사진이 S3 서버에 남아있어 불필요하게 용량을 차지하는 문제를 인지하였다. 따라서, 업로드 시 S3의 기존 파일을 삭제하여 불필요한 이미지를 최소화하였다.

자료) 이미지 삭제 로직

![이미지 삭제 로직](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/3b01dc03-c68e-4964-9c0b-bee9bd96e3f9/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2022-02-06_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_2.26.04.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20220205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20220205T172626Z&X-Amz-Expires=86400&X-Amz-Signature=ad59cf810cdac8b7dce3b72b68350fa82ecbe7f441905b5af64d741da653b216&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E1%2584%2589%25E1%2585%25B3%25E1%2584%258F%25E1%2585%25B3%25E1%2584%2585%25E1%2585%25B5%25E1%2586%25AB%25E1%2584%2589%25E1%2585%25A3%25E1%2586%25BA%25202022-02-06%2520%25E1%2584%258B%25E1%2585%25A9%25E1%2584%258C%25E1%2585%25A5%25E1%2586%25AB%25202.26.04.png%22&x-id=GetObject)