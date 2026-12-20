<blockquote>
<p><strong>한 줄 요약</strong>
EC2는 클라우드에 <strong>가상 서버</strong>를 만들어 쓰는 AWS 서비스이고, 사용 방식에 맞는 <strong>요금제</strong>를 골라 비용을 줄일 수 있다.</p>
</blockquote>
<h2 id="1-aws-ec2란">1. AWS EC2란?</h2>
<p>EC2(Elastic Compute Cloud)는 클라우드 공간에 가상 서버를 만들어 다양한 애플리케이션을 돌릴 수 있는 서비스다. 이렇게 만든 가상 서버 하나하나를 <strong>인스턴스(Instance)</strong> 라고 부른다.</p>
<h3 id="인스턴스를-만들-때-정하는-것">인스턴스를 만들 때 정하는 것</h3>
<table>
<thead>
<tr>
<th>항목</th>
<th>설명</th>
</tr>
</thead>
<tbody><tr>
<td>AMI</td>
<td>운영체제와 기본 소프트웨어가 담긴 서버 이미지</td>
</tr>
<tr>
<td>인스턴스 유형</td>
<td>CPU, 메모리 같은 서버 사양 (예: <code>t3.micro</code>)</td>
</tr>
<tr>
<td>키 페어</td>
<td>SSH로 서버에 접속할 때 쓰는 키</td>
</tr>
<tr>
<td>보안 그룹</td>
<td>어떤 트래픽을 허용할지 정하는 가상 방화벽</td>
</tr>
<tr>
<td>EBS 볼륨</td>
<td>인스턴스에 연결해서 쓰는 디스크</td>
</tr>
<tr>
<td>IAM 역할</td>
<td>인스턴스가 S3 같은 다른 AWS 서비스에 접근할 때 쓰는 권한</td>
</tr>
</tbody></table>
<hr />
<h2 id="2-ec2-요금제">2. EC2 요금제</h2>
<p>EC2의 대표적인 요금제는 세 가지다.</p>
<table>
<thead>
<tr>
<th></th>
<th>온디맨드</th>
<th>리저브드</th>
<th>스팟</th>
</tr>
</thead>
<tbody><tr>
<td><strong>약정</strong></td>
<td>없음</td>
<td>1년 또는 3년</td>
<td>없음</td>
</tr>
<tr>
<td><strong>할인</strong></td>
<td>없음 (기준 가격)</td>
<td>최대 72%</td>
<td>최대 90%</td>
</tr>
<tr>
<td><strong>중간에 회수될 가능성</strong></td>
<td>없음</td>
<td>없음</td>
<td>있음</td>
</tr>
<tr>
<td><strong>어울리는 작업</strong></td>
<td>테스트, 개발 초기</td>
<td>오래 켜두는 서버</td>
<td>중단돼도 되는 작업</td>
</tr>
</tbody></table>
<h3 id="온디맨드on-demand">온디맨드(On-Demand)</h3>
<p>약정 없이 <strong>사용한 만큼 지불</strong>하는 방식이다. 요금은 초 단위로 계산되고, 최소 1분 요금이 부과된다.</p>
<p>주로 소프트웨어 검증이나 테스트 단계에서 많이 사용된다. 테스트가 언제 끝날지는 아무도 모르기 때문에, 비용을 미리 확정하지 않아도 되는 온디맨드가 잘 맞는다. 개발 기간이 비교적 짧거나 끝나는 시점을 알 수 없는 개발 초기 단계에 유용하다.</p>
<h3 id="리저브드reserved-예약">리저브드(Reserved, 예약)</h3>
<p><strong>1년 또는 3년 사용을 약정</strong>하고 온디맨드보다 저렴하게 쓰는 방식이다. 특정 서버를 빌려두는 것이 아니라, 약정한 조건과 맞는 인스턴스에 할인 요금이 적용된다.</p>
<p>필요한 사양이 자주 바뀌지 않고, 1년 이상 꾸준히 켜둘 서버라면 권장한다. 반대로 약정은 취소할 수 없어서, 인스턴스를 쓰지 않아도 약정 기간이 끝날 때까지 비용이 나간다.</p>
<p>약정한 사양을 바꿀 수 있는 범위는 종류에 따라 다르다.</p>
<table>
<thead>
<tr>
<th>종류</th>
<th>할인율</th>
<th>변경 범위</th>
</tr>
</thead>
<tbody><tr>
<td>표준(Standard)</td>
<td>더 높음</td>
<td>같은 인스턴스 패밀리 안에서 크기 변경 가능 (조건 있음)</td>
</tr>
<tr>
<td>컨버터블(Convertible)</td>
<td>더 낮음</td>
<td>다른 패밀리나 운영체제로 교환 가능</td>
</tr>
</tbody></table>
<h3 id="스팟spot">스팟(Spot)</h3>
<p><strong>AWS에서 남는 EC2 용량을 저렴하게</strong> 쓰는 방식이다. 할인율이 가장 높지만, AWS가 용량을 다시 필요로 하면 인스턴스가 중단될 수 있다. 중단되기 2분 전에 알림이 온다.</p>
<p>언제 중단될지 미리 알 수 없으므로, 중간에 멈춰도 다시 실행하면 되는 작업에 어울린다. 데이터 분석, 배치 작업, 백그라운드 처리가 대표적이다.</p>
<blockquote>
<p><strong>스팟은 입찰해서 사는 것 아닌가?</strong>
예전에는 입찰 방식이었지만, 2017년 11월에 바뀌었다. 지금은 입찰 없이 요청하고 그 시점의 스팟 가격을 낸다. 스팟 가격은 AWS가 장기적인 수요와 공급에 따라 조금씩 조정한다.</p>
</blockquote>
<h3 id="세이빙-플랜savings-plans">세이빙 플랜(Savings Plans)</h3>
<p>리저브드처럼 1년 또는 3년을 약정하지만, 인스턴스 사양이 아니라 <strong>시간당 사용 금액</strong>을 약정한다. 할인율은 최대 72%로 리저브드와 비슷하면서 사양을 바꾸기가 더 쉽다. 그래서 AWS도 지금은 리저브드보다 세이빙 플랜을 권장한다.</p>
<hr />
<h2 id="3-인스턴스를-끄면-요금도-멈출까">3. 인스턴스를 끄면 요금도 멈출까?</h2>
<p>인스턴스를 끄는 방법에는 <strong>중지(Stop)</strong> 와 <strong>종료(Terminate)</strong> 가 있다. 이름은 비슷하지만 결과는 완전히 다르다.</p>
<table>
<thead>
<tr>
<th></th>
<th>중지(Stop)</th>
<th>종료(Terminate)</th>
</tr>
</thead>
<tbody><tr>
<td><strong>의미</strong></td>
<td>서버를 잠시 끔</td>
<td>서버를 영구 삭제</td>
</tr>
<tr>
<td><strong>다시 시작</strong></td>
<td>가능</td>
<td>불가능</td>
</tr>
<tr>
<td><strong>인스턴스 요금</strong></td>
<td>멈춤</td>
<td>멈춤</td>
</tr>
<tr>
<td><strong>루트 볼륨</strong></td>
<td>유지됨</td>
<td>기본적으로 삭제됨</td>
</tr>
<tr>
<td><strong>EBS 저장 요금</strong></td>
<td>계속 나감</td>
<td>남아 있는 볼륨이 있으면 나감</td>
</tr>
</tbody></table>
<p>중지한 인스턴스를 다시 시작하면 <strong>퍼블릭 IP가 바뀐다.</strong> 주소를 고정해야 한다면 탄력적 IP(Elastic IP)를 사용한다.</p>
<hr />
<h2 id="정리">정리</h2>
<ul>
<li>EC2는 클라우드에 가상 서버를 만드는 서비스이고, 그 서버 하나를 <strong>인스턴스</strong>라고 한다.</li>
<li>사용 기간을 알 수 없으면 <strong>온디맨드</strong>를 쓴다.</li>
<li>1년 이상 꾸준히 쓸 서버라면 <strong>리저브드</strong>나 <strong>세이빙 플랜</strong>을 검토한다.</li>
<li>중단돼도 괜찮은 작업이라면 <strong>스팟</strong>으로 비용을 크게 줄일 수 있다.</li>
<li>중지와 종료는 다르다. 중지해도 <strong>EBS 요금은 계속 나간다.</strong></li>
</ul>
<h2 id="참고-자료">참고 자료</h2>
<ul>
<li><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html">AWS 공식 문서 - EC2 요금 옵션</a></li>
<li><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-reserved-instances.html">AWS 공식 문서 - 리저브드 인스턴스</a></li>
<li><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html">AWS 공식 문서 - 스팟 인스턴스</a></li>
<li><a href="https://aws.amazon.com/blogs/compute/new-amazon-ec2-spot-pricing/">AWS 블로그 - 스팟 요금 모델 변경</a></li>
<li><a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html">AWS 공식 문서 - 인스턴스 수명 주기</a></li>
</ul>