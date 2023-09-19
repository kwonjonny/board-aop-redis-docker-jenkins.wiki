<div class="markdown-body">
<h1><a id="user-content-floppy_disk-mysql-architecture" class="anchor" aria-hidden="true" tabindex="-1" href="#floppy_disk-mysql-architecture"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>MySQL Architecture</h1>
<ol>
<li>
<p><strong>원인 :</strong> Board_Member의 Service Layer에 속해있는 거의 모든 메소드가 데이터베이스에 쿼리 요청을 보냅니다.</p>
</li>
<li>
<p><strong>문제 :</strong> 많은 사람들이 서비스를 사용하고 있다면 현재 사용하고 있는 MySQL 서버가 Scale UP되어 있더라도<br>
서버 한대가 모든 트래픽을 견디기에는 한계가 있습니다.</p>
</li>
<li>
<p><strong>결과 :</strong> 그로 인해 데이터베이스에 장애가 발생한다면 <strong>운영 중인 서비스가 바로 타격</strong> 을 입게됩니다.</p>
</li>
</ol>
<ul>
<li>
<strong>따라서,</strong> <strong>Replication을 사용</strong> 하여 MySQL의 <strong>Master - Slave 환경을 구축</strong> 했습니다.</li>
</ul>
<h1><a id="user-content-video_game-how-to-manage" class="anchor" aria-hidden="true" tabindex="-1" href="#video_game-how-to-manage"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>How to Manage</h1>
<ul>
<li>
<p>서비스용으로 가장 자주 사용되는 <strong>Replication 형태</strong> 인 1:M 복제는<br>
하나의 Master MySQL 서버에 2개 이상의 Slave MySQL 서버를 연결시키는 형태입니다.</p>
</li>
<li>
<p>Board_Member에서는 1:M 복제를 사용하지만 좀 더 간소화한 형태인 <strong>1:1로 적용</strong> 되어 있습니다.</p>
</li>
<li>
<p><strong>Master 서버</strong> 는DELETE, INSERT , UPDATE의 쓰기, 변경등의 작업을<br>
<strong>Slave 서버</strong> 는 SELECT 의 Read Only 작업을 담당합니다.</p>
</li>
</ul>
</div>