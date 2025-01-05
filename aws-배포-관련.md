## 1. aws 배포 관련

1. 도매인 구매 관련
    1. 결제가 정상적으로 진행되지 않음
      ![스크린샷 2024-06-03 오전 2 07 16](https://github.com/Quad8/quad8-front/assets/155048805/14e4a4d2-6ed7-4f74-8b81-a61e806dfe46)
    2. aws측에 직접 문의하여 계정 검토 진행 ⇒ 하루만에 구매 가능 피드백 회신      
      ![image](https://github.com/user-attachments/assets/52ab3bb8-01d2-4d4a-a257-d1625df833a7)
    3. [[keydeuk.com](http://keydeuk.com/)](http://keydeuk.com) 도메인 14$에 구매 완료
    


    
2. Next.js의 `output: “export”` 를 사용한 배포
    1. 작업 진행
        1. Next.js의 `output: “export”`를 사용한 static HTML을 직접 만들어서 s3로 업로드 한 다음 aws의 CDN서비스인 CloudFront를 이용
        2. CloudFront 배포용 git actions deploy CI / CD 구축
    2. 문제 사항
        1. SSG에서는 문제 없지만 SSR에서는 미들웨어 API를 참조하지 못하는 상황 발생 ⇒ 서버가 따로 존재하지 않고, HTML만 존재하는 정적 배포상태 이므로 당연하게도 SSR 방식이 정상적으로 돌아가질 않음
3. 프리티어 요금제를 사용한 EC2 공짜로 이용하기
    1. 도메인 구매와 함께 이용할 수 있을줄 알았던 배포는 호스팅이라는 영역이 따로 존재했음
        1. 호스팅 ⇒ 파일을 저장, 유지, 관리하기 위한 물리적 서버를 제공하는 것
            
            > **웹 호스팅과 도메인 이름의 차이점은 무엇인가요?**
            > 
            > 
            > 웹 호스팅은 웹 사이트 또는 웹 애플리케이션에 인터넷 상의 서버 또는 컴퓨터를 제공합니다. 반면 도메인 이름은 사용자가 서비스 공급자를 찾을 수 있도록 애플리케이션에 주소를 제공합니다.
            > 
            > ### 도메인 이름
            > 
            > 인터넷에서는 모든 시스템에 IP 주소라는 고유한 번호가 할당됩니다. 사용자는 이 IP 주소를 사용하여 시스템과 해당 시스템의 웹 사이트 또는 리소스를 찾습니다. IP 주소는 기억하기 어려울 수 있습니다. 따라서 도메인 이름 레지스트리는 도메인 이름 시스템(DNS)을 사용하여 IP 주소를 기억하기 쉬운 웹 사이트 이름에 매핑합니다. 이러한 레지스트리는 도메인 이름이라는 웹 사이트 이름을 웹 호스팅 서버의 IP 주소에 매핑합니다.
            > 
            > 사용자가 웹 사이트를 방문하려면 브라우저에 도메인 이름을 입력합니다. 예를 들어 AWS 웹 사이트의 도메인 이름은 [[aws.amazon.com](https://aws.amazon.com/)](https://aws.amazon.com/)입니다.
            > 
            > ### 도메인 이름 등록
            > 
            > World Wide Web에서 사이트에 액세스할 수 있도록 하려면 웹 호스팅 서비스 계정과 등록된 도메인 이름이 모두 필요합니다. 이름은 선택할 수 있지만 도메인 이름 레지스트리에 등록하려면 소정의 요금을 내야 합니다. 그런 다음 웹 호스팅 계정을 공식 웹 사이트 주소로 등록된 도메인 이름에 연결할 수 있습니다.
            > 
            > - 출처
            > https://aws.amazon.com/ko/what-is/web-hosting/
            
        2. 호스팅을 안하면 누군가의 컴퓨터에서 직접 server를 돌려야 하는건가? 싶음
    2. EC2 를 사용한 서버 구축
        1. `route53`에서 도메인 준비
           - 도메인 서버가 맞지 않는 문제가 발생하여 우여곡절 끝에 문의로 해결
             ![image](https://github.com/user-attachments/assets/58579ed9-3222-47a9-995b-8579c1231bc6)

        2. 준비된 도메인에 HTTPS 인증서 **`AWS Certificate Manager(ACM)` 발급**
        3. EC2 인스턴스 생성 ⇒ ubuntu22.0 사용 프리티어 요금제 적용
        4. EC2 인스턴스로 연결 접속하여 node.js등 필수 요소 설치와 프로젝트 폴더 git clone 진행 후 npm run build && start 작동 확인
        5. EC2 인스턴스 및 프로젝트에 배포자동화 pipeline 구축
        6. 이제 route53 도메인과 연결하면 짜잔 배포 완료인 상황에서 문제 발생
            1. 문제상황
                1. 도메인과 호스팅서버 연결에서의 어려움
                    1. 탄력적 IP (Elastic IP)
                        1. 원격 호스팅 서버는 재부팅 혹은 종료 후 재시작이 되면 접속 가능한 퍼블릭 IP가 변경됨
                        2. 탄력력 IP는 접속 가능한 IP를 고정으로 제공해주는 서비스
                        3. 이걸 안쓰면 퍼블릭 IP 가 변경되는걸 인스턴스 페이지에서 직접 추적해야 함
                        4. 이걸 사용하면 도메인 연결도 손쉽게 가능한걸로 알고 있음
                        5. 하지만.. 24년 2월 부터 aws 요금 정책이 변경되어 한달에 6천원 가량 요금이 발생하는것으로 변경
                        - https://assaeunji.github.io/aws/2020-03-30-elastic-ip/
                        
                        - https://dev.classmethod.jp/articles/rate-policy-for-aws-public-ipv4-addresses-will-change-kr/
                    2. EC2 인스턴스에 로드밸런싱 적용
                        1. 대상 그룹으로 포트 지정 ⇒ 현재 호스팅 서버 port 3000 사용
                            1. http 80 ⇒ port 3000 으로 이동
                            2. https 443 ⇒ port 3000 으로 이동
                        2. 현재 이런 방식으로 접근중인데… 도메인으로 연결까지는 되고있지 않은 상황입니다.
                        3. https 인증관련해서 뭔가 시스템적으로 막힌거같아서 aws문의 대기중입니다
                        4. 24.06.04 기준 퍼블릭 ip로 접속 가능
            2. codeDeploy를 사용한 배포에서의 지연시간
                1. 배포시간이 길게는 1시간이 넘어가는 경우가 발생
                2. 세부 이벤트 확인 결과 BlockTraffic 등에서 많은 지연시간이 발생하는것으로 확인
                3. 인스턴스 로드밸런싱 대상그릅에서 등록취소지연 기본값 수정 300 ⇒ 60
                4. 상태검사 설정 완화 진행
4. 배포 이후 요금 청구 발생
    1. 확인 결과 `IPv4` 주소 사용으로 비용이 청구되는 것을 확인
      ![image](https://github.com/user-attachments/assets/4947f024-2d10-409b-b17d-3ea28591d9ac)
    2. 사용중인 VPC 확인 결과 EC2에 부여된 public IP 이외 ALB에서 추가적으로 사용중인 2개의 ip주소 확인
      ![image](https://github.com/user-attachments/assets/b0c94b64-e53e-4825-be2a-17fe1e25b3c4)
      ![image](https://github.com/user-attachments/assets/e2fe8add-dee7-4f30-abdc-c0a0f323aa17)
3. 구글링을 통해 여러 블로그와 커뮤니티 확인 결과 Nginx를 사용하면 자체 SSL발급과 도메인 호스팅이 가능하다는 것을 알게됨
    1. [https://homebody-coder.tistory.com/entry/Nginx-AWS-EC2를-활용하여-React와-Node-서버-배포해보기-1탄](https://homebody-coder.tistory.com/entry/Nginx-AWS-EC2%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-React%EC%99%80-Node-%EC%84%9C%EB%B2%84-%EB%B0%B0%ED%8F%AC%ED%95%B4%EB%B3%B4%EA%B8%B0-1%ED%83%84)
    2. [https://velog.io/@naringst/ec2로-next-배포한-환경에서-nginx로-https-설정하기](https://velog.io/@naringst/ec2%EB%A1%9C-next-%EB%B0%B0%ED%8F%AC%ED%95%9C-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-nginx%EB%A1%9C-https-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)
    3. [[https://velog.io/@100journey/웹서버에-HTTPS-적용하기-Lets-Encrypt-Nginx-AWS-EC2](https://velog.io/@100journey/%EC%9B%B9%EC%84%9C%EB%B2%84%EC%97%90-HTTPS-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-Lets-Encrypt-Nginx-AWS-EC2)](https://velog.io/@100journey/%EC%9B%B9%EC%84%9C%EB%B2%84%EC%97%90-HTTPS-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-Lets-Encrypt-Nginx-AWS-EC2)
    4. EC2 서버에 맞는 명령어로 해당 블로그 내용을 참고해서 따라가면 경제적으로 배포가 가능하다.
4. 적용 후 문제 발생
    ![image](https://github.com/user-attachments/assets/75485e85-a7da-4e0d-ad2c-70b39e865669)
    1. https://inchan.dev/posts/202403051214/
    2. https://blog.stackframe.dev/55
    3. 위 블로그 내용에도 있지만 프록싱을 통한 HTTPS 적용시 네트워크 속도가 저하되는 문제가 발생하는듯 하다
    4. 괜찮을거라 생각했지만 속도 차이가 너무 심해서 다시 로드밸런서 사용으로 롤백을 고민해 봐야겠다.
        1. 08.22 갑작스러운 프리티어 요금 경보로 인해 원인 파악 진행
            ![image](https://github.com/user-attachments/assets/ba6edcea-02d7-4366-958c-f4ae17a470a7)
            1. 예상 문제점
                1. 마지막 merge pr로 인한 네트워크 무한 호출
                2. Nginx 프록싱으로 인한 AWS Data Transfer 문제 발생
                    1. [https://velog.io/@jminkyoung/AWS-EC2-인스턴스-지역-변경시-요금발생](https://velog.io/@jminkyoung/AWS-EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%A7%80%EC%97%AD-%EB%B3%80%EA%B2%BD%EC%8B%9C-%EC%9A%94%EA%B8%88%EB%B0%9C%EC%83%9D)
        2. https://shortcuts.tistory.com/56
        3. 08.22 ALB를 통한 호스팅으로 롤백 진행
    5. vercel 배포로 시도해도 될거같은데 이건 fork브랜치만 해당되는듯?

## 2024.12.09 추가
![image](https://github.com/user-attachments/assets/898785c6-e9fd-4ee6-9efa-80ec50187319)
- 현재 aws 배포 유지중
- 월 평균 요금 2만원 청구

## 2024.12.12 추가
![image](https://github.com/user-attachments/assets/a6422851-cb04-44bc-93d1-14610141838e)
- AWS 프리티어 기본 요금인 Data Transfer 100GB 를 넘는 데이터 요청 발생 (약 500GB)
  - AWS 프리티어 요금 이상의 비용 발생
  - Vercel로 배포 이동 및 도메인 재연결 (keydeuk.com 유지)
  - Vercel로 이동 후 Vercel log에서 이상 현상 발견
![image](https://github.com/user-attachments/assets/2992e65b-182e-431f-96d6-d119986a4af3)
  - 호스팅중인 keydeuk.com 주소의 shop페이지로 무수한 요청이 발생하는것을 발견
  - 이유를 찾아본 결과 악성봇과 디도스 그리고 인터넷 크롤러의 요청으로 발생하는것으로 확인
  - vercel의 bad bot block 적용 및 관련 자료 확인 후 동일하게 적용
    - 참고자료: 
      - https://github.com/orgs/vercel/discussions/74#discussioncomment-7742152
      - https://vercel.com/templates/other/block-bad-bots-firewall-rule
      - https://aegypius.tistory.com/entry/%EC%95%85%EC%84%B1bot-%EC%B0%A8%EB%8B%A8%ED%95%98%EA%B8%B0-feat-mj12botcommajestic12
![image](https://github.com/user-attachments/assets/dcda7a60-4fe9-4c85-843a-238540d07d93)
  - 적용 이후 요청 재확인 완료
 
## 2024.12.24 추가
![image](https://github.com/user-attachments/assets/2f9d8450-bf45-492c-ae19-2beeded0b3d6)

백엔드 배포 종료로 인하여 프로젝트 일부 서비스 이용 불가
배포는 vercel 기반으로 유지중

