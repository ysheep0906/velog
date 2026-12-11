<p><img alt="" src="https://velog.velcdn.com/images/ysheep0906/post/37a92f35-af6c-4c73-a136-0a9e91529dc7/image.png" /></p>
<h2 id="pod란">Pod란?</h2>
<p>쿠버네티스에서는 컨테이너 애플리케이션의 기본 단위를 <strong>파드(Pod)</strong>라고 부르며, _<strong>1개 이상의 컨테이너로 구성된 컨테이너의 집합</strong>_이다. 1개의 파드에는 1개의 컨테이너가 존재할 수도 있고, 여러 개의 컨테이너가 존재할 수도 있습니다. </p>
<p>만약 동일한 Nginx 컨테이너를 여러 개 생성하고 싶다면 1개의 Nginx 컨테이너가 들어있는 <em>동일한 파드를 여러 개 생성하면 된다.</em></p>
<h2 id="pod-사용하기">Pod 사용하기</h2>
<p>nginx-pod.yaml</p>
<pre><code>apiVersion: v1
kind: Pod
metadata:
  name: my-nginx-pod
spec:
  containers:
  - name: my-nginx-container
    image: nginx:latest
    ports:
    - containerPort: 80
      protocol: TCP</code></pre><ul>
<li><strong>apiVersion</strong>: YAML 파일에서 정의한 오브젝트의 API 버전을 나타냄</li>
<li><strong>kind</strong>: 리소스의 종류를 나타냄. 리소스 오브젝트 종류는 <code>kubectl api-resources</code> 명령어의 KIND 항목에서 확인할 수 있음</li>
<li><strong>metadata</strong>: 라벨, 주석, 이름 등과 같은 리소스의 부가 정보</li>
<li><strong>spec</strong>: 리로스를 생성하기 위한 자세한 정보들(예: 파드에서 실행될 컨테이너 정보)</li>
</ul>
<h3 id="yaml-적용">YAML 적용</h3>
<p>YAML 파일을 적용하여 파드를 생성한다.</p>
<p>쿠버네티스의 리소스(파드, 서비스, 디플로이먼트 등)는 모두 <strong>선언형</strong>(Declarative) 방식으로 관리된다.YAML 파일(nginx-pod.yaml)에는 파드의 스펙(이미지, 포트, 환경변수 등)이 정의되어 있으며, 이 명령을 실행하면 API 서버가 이를 받아 실제 클러스터에 파드를 생성한다.</p>
<pre><code>kubectl apply -f nginx-pod.yaml</code></pre><h3 id="목록-조회">목록 조회</h3>
<p>현재 클러스터 내 파드 목록을 자세히 조회한다.</p>
<p>기본 kubectl get pods는 이름과 상태만 보여주지만,
<strong>-o wide</strong> 옵션을 추가하면 다음 정보를 함께 볼 수 있다.</p>
<p>NODE: 파드가 어느 노드에서 실행 중인지</p>
<ul>
<li>IP: 파드의 클러스터 내부 IP</li>
<li>READY: 컨테이너 준비 상태</li>
<li>STATUS: Running, Pending, CrashLoopBackOff 등</li>
</ul>
<pre><code>kubectl get pods -o wide</code></pre><h3 id="로그-확인">로그 확인</h3>
<p>파드 안의 특정 컨테이너 로그를 실시간으로 확인한다.</p>
<ul>
<li><p>-c 옵션: 멀티 컨테이너 파드에서 컨테이너 이름을 지정하는 부분</p>
</li>
<li><p>-f 옵션: follow, 즉 로그를 실시간 스트리밍 모드로 출력</p>
</li>
</ul>
<pre><code>kubectl logs -f nginx-pod -c my-nginx-container</code></pre><h3 id="컨테이너-접속">컨테이너 접속</h3>
<p>파드 내부 컨테이너에 직접 접속하여 셸을 실행한다.</p>
<ul>
<li><p>-it: 상호작용 모드(interactive + tty)로 접속</p>
</li>
<li><p>-- sh: 컨테이너 안에서 sh 셸을 실행</p>
</li>
</ul>
<p>이 명령으로 컨테이너 내부에 직접 들어가 curl, ping, cat, env 등 명령어를 사용하며 네트워크나 환경변수를 확인할 수 있다.</p>
<pre><code>kubectl exec -it nginx-pod -- sh</code></pre><h3 id="파드-삭제">파드 삭제</h3>
<p>지정된 파드를 클러스터에서 삭제한다.</p>
<p>이 명령을 실행하면 <strong>API Server</strong>는 해당 파드의 “종료 요청”을 전달</p>
<p><strong>kubelet</strong>이 graceful termination을 수행</p>
<p>이후 컨테이너가 종료되고, 파드가 사라진다.</p>
<pre><code>kubectl delete pod nginx-pod</code></pre>