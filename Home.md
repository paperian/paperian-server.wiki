Welcome to the paperian wiki!

## wiki 에선...
paperian의 개발/기술에 관한 모든 것을 문서화 하고 공유합니다.

## 개발 참여
- pavlov's dog에게 연락 (혹은 ranspirit에게 트렐로 초대 간곡히 부탁)

## 환경
- ubuntu:18.04, aws ec2

## 설치한 것들(일단 메모)
```
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install -y nodejs

sudo npm i -g express-generator

sudo npm i sequelize-cli
```

## 개발시 꼭 알아야 하는 것
- ES6 문법 (promise, async/await, 객체에서 key 꺼내기, ... )
- [자료 정리중](#)

## AWS에서 DB를 생성 하고 이해하기 위한 선행 지식
- (Virtual Private Cloud, Subnet, Gateway, DHCP, CIDR)
- https://kimdoky.github.io/deploy/2017/05/14/AWS-default-vpc.html 

## DB 설정 (AWS 용어 숙지)
- http://blog.saltfactory.net/how-to-start-mysql-on-aws/

## node Sequelize 사용법
- [공홈문서](http://docs.sequelizejs.com/manual/tutorial/migrations.html)
    - [queryInterface](http://docs.sequelizejs.com/class/lib/query-interface.js~QueryInterface.html)
    - [migration](https://sequelize.readthedocs.io/en/latest/docs/migrations/)
    - [datatype](http://docs.sequelizejs.com/manual/tutorial/models-definition.html)
    - [association](http://docs.sequelizejs.com/class/lib/associations/base.js~Association.html)
- 한국 블로그엔 하나 같이 마이그레이션 및 association을 제대로 다룬 곳이 단 한 군데도 없어서  
  (제대로 아는 사람이 하나도 없는 듯)
    - 해당 내용을 다룬 외국 블로그를 찾음 [링크](https://medium.com/@andrewoons/how-to-define-sequelize-associations-using-migrations-de4333bf75a7)
    - 여기가 짱
- [필독-migrations-model은 직접 수정해서 싱크 맞춰야함](https://stackoverflow.com/questions/21105748/sequelize-js-how-to-use-migrations-and-sync)
    - 결론: migration up/down 작성 후, 해당 내용대로 models를 직접 수정해주자. 그런 다음 db:migrate으로 마무리
- [튜토리얼 블로그 1](http://webframeworks.kr/tutorials/expressjs/expressjs_orm_one/)
- [튜토리얼 블로그 2](https://hyunseob.github.io/2016/03/27/usage-of-sequelize-js/)
- [마이그레이션](http://blog.jeonghwan.net/sequelize-migration/)
    - https://github.com/wonism/TIL/tree/master/back-end/nodejs/sequelize-cli-example
    - https://victorydntmd.tistory.com/27
    - https://jongmin92.github.io/2017/04/08/Node/sequelize/
- [마이그레이션 환경에서 paranoid 추가](https://stackoverflow.com/questions/27292521/sequalizejs-adding-paranoid-configuration-to-an-existing-table)

## S3 설정
- [참고자료](https://victorydntmd.tistory.com/70)
- 버킷 생성 (권장사항 모두 False)
- AWS Access / Secret Key 생성
- express multer-s3로 업로드