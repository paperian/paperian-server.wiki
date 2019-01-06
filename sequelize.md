## Sequelize 사용법
- [공홈문서](http://docs.sequelizejs.com/manual/tutorial/migrations.html)
    - [queryInterface](http://docs.sequelizejs.com/class/lib/query-interface.js~QueryInterface.html)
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


## 기타 메모
- SET NULL :A foreign key with "set null on delete" means that if a record in the parent table is deleted, then the corresponding records in the child table will have the foreign key fields set to null. The records in the child table will not be deleted.

- CASCADE : Delete or update the row from the parent table, and automatically delete or update the matching rows in the child table. ... If an ON UPDATE CASCADE or ON DELETE CASCADE subclause is only defined for one FOREIGN KEY clause, cascading operations fail with an error.2015. 3. 18.