`전제조건`
- 현재 이 프로젝트에서 사용하는 기술스택은 spring-boot2이다.
- 물론, 테스트는 기본적으로 작성하는 상황에 맞게 잘 작성해야 한다.
- Integration-Test는 정말 잘 작성해야 한다. (spring을 포함한 모든 Bean을 test수행시에 올리기 때문에, 테스트 수행시간이 길어짐)
(최악의 경우에는 테스트 수행시간이 너무 길어져 ci가 밀린다.)
- Unit-Test는 MockBean을 잘 이용하자. (이것만 잘 활용해도 테스트 수행시간을 상당히 줄임과 동시에, 원하는 테스트 결과를 얻을 수 있다.)

`스프링 부트 1.4 이후 제공되는 Slicing-Test를 적극 활용하자`
- @WebMvcTest
- @DataJpaTest
- ...
- 이를 이용해, 보통의 integration-test인 Controller를 테스트하는것의 수행시간을 단축시킬 수 있다.