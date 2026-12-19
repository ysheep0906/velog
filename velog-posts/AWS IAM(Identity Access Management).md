<blockquote>
<p><strong>한 줄 요약</strong>
IAM은 <strong>누가</strong>, <strong>어떤 리소스에</strong>, <strong>무엇을 할 수 있는지</strong>를 관리하는 AWS 서비스다.</p>
</blockquote>
<h2 id="1-aws-iam이란">1. AWS IAM이란?</h2>
<p>IAM(Identity and Access Management)은 누가 어떤 리소스나 서비스를 사용할 수 있는지, 접근 레벨과 권한을 관리하는 AWS 서비스다.</p>
<p>대부분의 AWS 리소스는 리전(Region)에 따라 제공되는 서비스와 기능이 다르지만, IAM은 <strong>글로벌(Global) 서비스</strong>다. 따라서 리전을 따로 설정할 필요가 없다.</p>
<hr />
<h2 id="2-루트-유저와-iam-유저">2. 루트 유저와 IAM 유저</h2>
<p>AWS 계정을 처음 만들면 <strong>루트 유저</strong>가 생긴다. 루트 유저는 계정 안의 모든 리소스를 사용할 수 있고, 새로운 유저를 만들거나 그 유저의 권한을 직접 조작할 수도 있다.</p>
<p>권한이 강력한 만큼 유출되면 계정 전체가 위험해진다. 그래서 평소 작업은 필요한 권한만 가진 별도의 관리자로 하고, 루트 유저는 꼭 필요할 때만 사용한다.</p>
<h3 id="aws에-접근하는-방법">AWS에 접근하는 방법</h3>
<p>IAM 유저는 접근 방법에 따라 사용하는 자격 증명이 다르다.</p>
<table>
<thead>
<tr>
<th>접근 방법</th>
<th>사용하는 자격 증명</th>
</tr>
</thead>
<tbody><tr>
<td>AWS 콘솔(웹)</td>
<td>유저 이름 + 비밀번호</td>
</tr>
<tr>
<td>CLI, SDK, API</td>
<td>액세스 키 + 비밀 키</td>
</tr>
</tbody></table>
<blockquote>
<p><strong>MFA(다요소 인증)</strong>
비밀번호 외에 인증 수단을 하나 더 요구하는 기능이다. 루트 유저는 MFA 등록이 필수이고, IAM 유저도 설정하는 것이 좋다.</p>
</blockquote>
<hr />
<h2 id="3-접근-권한-관리">3. 접근 권한 관리</h2>
<p>데이터베이스를 생각해보자. 테이블을 생성하고, 삽입하고, 읽고, 수정하는 등 다양한 액션을 취할 수 있다. IAM에서는 <strong>이 액션마다 권한을 따로 부여</strong>할 수 있다.</p>
<p>DynamoDB를 예로 들면 다음과 같다.</p>
<table>
<thead>
<tr>
<th>하고 싶은 일</th>
<th>IAM 액션</th>
</tr>
</thead>
<tbody><tr>
<td>테이블 생성</td>
<td><code>dynamodb:CreateTable</code></td>
</tr>
<tr>
<td>데이터 삽입</td>
<td><code>dynamodb:PutItem</code></td>
</tr>
<tr>
<td>데이터 읽기</td>
<td><code>dynamodb:GetItem</code></td>
</tr>
<tr>
<td>데이터 수정</td>
<td><code>dynamodb:UpdateItem</code></td>
</tr>
</tbody></table>
<h3 id="최소-권한-원칙">최소 권한 원칙</h3>
<p>IAM을 사용하는 목적은 <strong>최소 권한 원칙(Principle of Least Privilege)</strong> 을 적용하는 것이다. 특정 리소스에만 접근하고, 특정 데이터만 불러오거나 수정할 수 있도록 제약을 두어 꼭 필요한 권한만 준다.</p>
<hr />
<h2 id="4-iam의-네-가지-구성-요소">4. IAM의 네 가지 구성 요소</h2>
<table>
<thead>
<tr>
<th>구성 요소</th>
<th>한 줄 설명</th>
</tr>
</thead>
<tbody><tr>
<td>유저(User)</td>
<td>AWS 리소스를 사용하는 개별 주체</td>
</tr>
<tr>
<td>그룹(Group)</td>
<td>유저를 묶어 권한을 한 번에 관리하는 단위</td>
</tr>
<tr>
<td>역할(Role)</td>
<td>필요할 때 맡아서 쓰는 임시 권한</td>
</tr>
<tr>
<td>정책(Policy)</td>
<td>허용하거나 거부할 작업을 적은 문서</td>
</tr>
</tbody></table>
<h3 id="유저user">유저(User)</h3>
<p>비밀번호나 액세스 키로 AWS 리소스를 사용하는 객체다.</p>
<h3 id="그룹group">그룹(Group)</h3>
<p>하나 혹은 여러 유저를 담는다. 접근 권한을 유저 개개인이 아닌 그룹에 적용할 수 있고, 그룹에 속한 모든 유저가 그 영향을 받는다.</p>
<p>예를 들어 <code>developers</code> 그룹에 정책을 연결해두면, 새로운 개발자가 들어왔을 때 그룹에 추가하기만 하면 된다.</p>
<h3 id="역할role">역할(Role)</h3>
<p>하나 혹은 여러 정책을 연결해 만드는 권한 묶음이다. 유저와 달리 비밀번호나 액세스 키가 없고, 역할을 맡으면(Assume) <strong>일정 시간 동안만 유효한 임시 자격 증명</strong>을 받는다.</p>
<p>역할은 유저나 그룹에 붙이는 것이 아니라, 허용된 대상이 필요할 때 맡아서 쓴다. 역할을 맡을 수 있는 대상은 다음과 같다.</p>
<ul>
<li>IAM 유저 (다른 AWS 계정의 유저도 가능)</li>
<li>EC2, Lambda 같은 AWS 서비스</li>
<li>외부 인증 시스템으로 로그인한 사용자</li>
</ul>
<p>예를 들어 EC2에서 S3 파일을 읽어야 한다면, 서버에 액세스 키를 저장하는 대신 S3 읽기 권한이 있는 역할을 EC2에 연결하면 된다.</p>
<h3 id="정책policy">정책(Policy)</h3>
<p>어떤 작업을 허용하거나 거부할지 JSON으로 작성한 문서다. AWS가 미리 만들어둔 <strong>AWS 관리형 정책</strong>을 쓸 수도 있고, 직접 만들 수도 있다.</p>
<ul>
<li><strong>정책 A</strong>: 데이터베이스 읽기 전용</li>
<li><strong>정책 B</strong>: 모든 작업을 할 수 있는 관리자 권한 (<code>AdministratorAccess</code>)</li>
</ul>
<p>정책 A를 DynamoDB의 <code>Orders</code> 테이블에 적용하면 이렇게 작성할 수 있다.</p>
<pre><code class="language-json">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;ReadOnlyOrdersTable&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: [
        &quot;dynamodb:GetItem&quot;,
        &quot;dynamodb:BatchGetItem&quot;,
        &quot;dynamodb:Query&quot;,
        &quot;dynamodb:Scan&quot;
      ],
      &quot;Resource&quot;: &quot;arn:aws:dynamodb:ap-northeast-2:123456789012:table/Orders&quot;
    }
  ]
}</code></pre>
<table>
<thead>
<tr>
<th>항목</th>
<th>의미</th>
</tr>
</thead>
<tbody><tr>
<td><code>Effect</code></td>
<td>허용(<code>Allow</code>)할지 거부(<code>Deny</code>)할지</td>
</tr>
<tr>
<td><code>Action</code></td>
<td>어떤 작업을</td>
</tr>
<tr>
<td><code>Resource</code></td>
<td>어떤 리소스에</td>
</tr>
</tbody></table>
<blockquote>
<p><strong>관리자 정책이 있으면 루트 유저와 같을까?</strong>
아니다. <code>AdministratorAccess</code> 정책이 있어도 루트 유저가 되지는 않는다. 단독 계정의 루트 비밀번호 변경처럼 루트 유저로 로그인해야만 할 수 있는 작업이 따로 있다.</p>
</blockquote>
<hr />
<h2 id="5-iam-정책-시뮬레이터">5. IAM 정책 시뮬레이터</h2>
<p>정책을 실제로 적용하기 전에 <strong>IAM 정책 시뮬레이터</strong>로 특정 유저에게 의도한 대로 작동하는지 확인할 수 있다. IAM 콘솔의 왼쪽 메뉴에서 <strong>Policy simulator</strong>를 선택하면 된다.</p>
<p>실제 AWS 요청을 보내지 않기 때문에 삭제 같은 위험한 작업도 안전하게 테스트할 수 있다. 다만 실제 환경과 결과가 다를 수 있으므로, 적용한 뒤에도 한 번 더 확인하는 것이 좋다.</p>
<ol>
<li><p>DynamoDBReadOnlyAccess의 권한만 준 test 사용자를 만들었다.
<img alt="" src="https://velog.velcdn.com/images/ysheep0906/post/7ad32cc1-4a34-4abd-8642-add37a2dfd69/image.png" /></p>
</li>
<li><p>모든 DynamoDB 작업을 시뮬레이션 돌렸을 때 query, describe와 같은 read 기능만 됨을 확인할 수 있다.
<img alt="" src="https://velog.velcdn.com/images/ysheep0906/post/f6c06c60-c702-4fe9-a1fa-9c79b8547d3d/image.png" /></p>
</li>
</ol>
<hr />
<h2 id="정리">정리</h2>
<ul>
<li>IAM은 AWS의 접근 권한을 관리하는 <strong>글로벌 서비스</strong>다.</li>
<li>루트 유저는 꼭 필요할 때만 쓰고, <strong>MFA</strong>를 설정한다.</li>
<li>권한은 <strong>정책</strong>으로 정의하고, 유저, 그룹, 역할에 연결한다.</li>
<li><strong>역할</strong>은 장기 키 없이 임시 자격 증명으로 권한을 사용하는 방법이다.</li>
<li>핵심은 꼭 필요한 권한만 주는 <strong>최소 권한 원칙</strong>이다.</li>
</ul>
<h2 id="참고-자료">참고 자료</h2>
<ul>
<li><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html">AWS 공식 문서 - IAM 역할</a></li>
<li><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html">AWS 공식 문서 - 루트 유저</a></li>
<li><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/Using_ManagingMFA.html">AWS 공식 문서 - IAM의 MFA</a></li>
<li><a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/policies_policy-simulator-how-to.html">AWS 공식 문서 - 정책 시뮬레이터 사용법</a></li>
</ul>