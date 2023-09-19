<div class="markdown-body">
<h1><a id="user-content-closed_book-redis-architecture" class="anchor" aria-hidden="true" tabindex="-1" href="#closed_book-redis-architecture"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Redis 아키텍처</h1>
<ol>
<li>
<p><strong>원인 :</strong> Board_Member의 많은 사람들이 서비스를 사용하고 있다면 <strong>Scale OUT</strong>으로 대용량 트래픽을 감당하게 됩니다.</p>
</li>
<li>
<p><strong>문제 :</strong> 대부분의 웹 서비스는 stateful한 서비스 입니다.<br>
서버에 저장된 사용자의 세션 정보를 기반으로 사용자 맞춤 서비스를 제공할수 있기 때문입니다.<br>
그러나 <strong>분산 서버 환경(Scale OUT)</strong> 에서 이를 구현하기란 쉽지 않습니다.<br>
각 서버마다 있는 세션 저장소에 저장되어 있는 세션 정보들이 다른 서버와 공유되지 않기 때문입니다.</p>
</li>
<li>
<p><strong>결과 :</strong> 사용자는 로그인을 하였지만 세션이 하나의 서버에만 저장되어 다른 서버에서 서비스 이용이 불가능하게 됩니다.</p>
</li>
</ol>
<ul>
<li>
<strong>따라서,</strong> 다수의 서버의 세션을 관리할 수 있는 <strong>Redis 서버를 따로 구현</strong>하였습니다.<br>
또한, 장애대응 및 Redis의 단점인 <strong>세션유실 방지</strong>를 위하여 Redis Replication을 사용하여<br>
<strong>Master - Slave</strong> 환경을 구축했습니다.</li>
</ul>
<h1><a id="user-content-video_game-how-to-manage" class="anchor" aria-hidden="true" tabindex="-1" href="#video_game-how-to-manage"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>How to Manage</h1>
<ul>
<li>
<strong>Redis</strong>는 휘발성을 가지고있는 메모리상의 데이터 저장소이기 때문에 항상 데이터가 <strong>유실될 문제</strong>를 안고 있습니다.<br>
그래서 <strong>데이터 복사 기능</strong>을 제공하는데 <strong>데이터를 복사해서 Slave용 레디스 서버 혹은 디스크로 전송</strong>하여<br>
<strong>저장하는 방식</strong>을 선택합니다.</li>
<li>Board_Member 의 Redis에는 인기있는 서비스의 세션을 저장하게 되는데<br>
<strong>세션 유실방지를 위하여 Master - Slave구조</strong>를 택하였습니다.<strong>
</div>