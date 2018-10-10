<pre>1. transient 상태
<code>
Member member = new Member();
member.setUsername("leesangpil");
member.setNickname("splee");
member.setRole(new Role(RoleEnum.ADMIN));    // 어디까지나 예...
</code></pre>
- hibernate가 객체들의 상태를 전혀 모르는 상태
- 현재 생성된 객체처럼 db에 들어갈지 안들어갈지도 모르는 상태
- 그냥 이 객체가 가비지 컬렉션 될 수도 있음

<pre>2. persistent 상태 (managed 상태)
<code>
memberRepository.save(member);
</code></pre>
- 이 순간 jpa, hibernate가 아는 상태가 된다
- but, save를 했다고 해서 db에 데이터가 들어가지 않음. (insert query가 동작하는게 아님.)
- hibernate가 persistent상태에서 객체를 관리하고 있다가, "어느시점이 되면 db에 싱크를 해야겠다." 하면 데이터를 저장하게 됨.
- 이 상태에서 hibernate가 1차캐싱을 하게 됨. (Session이라는 persistent context에 저장하게 됨)

<pre>3. removed 상태
<code>
memberRepository.delete();
</code></pre>
- 이 순간 jpa, hibernate가 아는 상태가 된다
- 위의 save와 비슷한 상태라고 생각하면 됨

<pre>4. detached 상태
<code>
public ... CrudMember(...) {
  // ... or return xxx;
}
</code></pre>
- transaction이 끝나서 session밖으로 나왔을때 상태
- 이 트랜잭션이 끝나게 되면 hibernate는 commit을 해야 한다.(예외를 던져서 롤백을 하지 않는 이상.)
- 이때, db에 저장하게 된다. (delete도 마찬가지) 위에서 말한 어느 시점이 바로 이 시점임
- 그리고 hibernate, jpa는 더 이상 위 객체에 대한 상태를 감지 할 수 없다.
- 만약 이 상태에서 hibernate를 사용을 하고 싶다면, re-attach해줘야 한다.
- 지원하는 메소드 : update, merge, saveOrUpdate ..

`그럼, 엔티티의 상태를 전이 시키고 싶다면??`
- 그 때, cascade를 사용하면 된다.
- 단, 조건이 있다.
- 엔티티의 관계가 parent-child 관계일 때, (member와 role은 parent와 child관계가 아님. 서로가 독립적인 관계.)
- 만약 member가 삭제되었을 때, role이 삭제되어야 한다면 parent-child 관계가 성립.
- ex) post와 comment는 cascade 조건이 성립된다.


### `단, 위에서 말한 모든것은 하나의 transaction안의 설명이다.`

## 추가 (callback)
<pre><code>
@PrePersist : before EntityManager.persist()
@PostPersist : after EntityManager.persist()
@PreUpdate : before database update
@PostUpdate : after database update
@PreRemove : before EntityManager.remove()
@PostRemove : after EntityManager.remove()
@PostLoad : ..
</code></pre>
