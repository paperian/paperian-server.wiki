Welcome to the paperian wiki!

## wiki 에선...
paperian의 개발/기술에 관한 모든 것을 문서화 하고 공유합니다.

## 개발 참여
- pavlov's dog에게 연락 (혹은 ranspirit에게 부탁)

## 환경
- ubuntu:18.04, aws ec2

## global or devOnly 설치한 것들
```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm i -g express-generator
sudo npm i -g sequelize-cli
(sequelize init)

npm i -g nodemon
npm i -D nodemon (서버 코드에 수정사항 생길 때 자동 재시작 해주는 모듈, 개발용) 
```

## 개발시 꼭 알아야 하는 것
- ES6 문법 (promise, async/await, 객체에서 key 꺼내기, ... ) 
    - [자료링크](https://github.com/songjein/node_study)

## AWS에서 DB를 생성 하고 이해하기 위한 선행 지식
- (Virtual Private Cloud, Subnet, Gateway, DHCP, CIDR)
- https://kimdoky.github.io/deploy/2017/05/14/AWS-default-vpc.html 

## DB 설정 (AWS 용어 숙지)
- http://blog.saltfactory.net/how-to-start-mysql-on-aws/

## node Sequelize 사용법
- [참고자료](https://github.com/songjein/node_study/tree/master/2018/09.sns_example#db-%EC%9D%B4%EB%A1%A0)

## passport 로그인 매커니즘 이해
- [참고자료](https://github.com/songjein/node_study/tree/master/2018/09.sns_example#%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84)

## S3 설정
- [참고자료](https://victorydntmd.tistory.com/70)
- 버킷 생성
    - 주의: s3 버킷 생성시 권장 사항을 모두 False로 해야 업로드가 된다
- AWS Access / Secret Key 생성
- express multer-s3로 업로드
+ 책참고
