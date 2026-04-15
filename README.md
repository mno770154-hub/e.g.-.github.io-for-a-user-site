# e.g.-.github.io-for-a-user-site
nothing
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>nothing-1-0 | Club Activity</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap');
    
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background: linear-gradient(135deg, #0a0a0a, #1a0033);
      color: #e0e0ff;
      display: flex;
      flex-wrap: wrap;
      gap: 28px;
      justify-content: center;
      padding: 30px 20px;
      margin: 0;
      min-height: 100vh;
    }
    
    .widget {
      background: #0f0f1e;
      border-radius: 20px;
      padding: 26px;
      width: 360px;
      box-shadow: 0 15px 40px rgba(0, 255, 150, 0.08);
      border: 2px solid #00ff9d;
      transition: all 0.3s ease;
    }
    
    .widget:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 50px rgba(0, 255, 150, 0.15);
      border-color: #00ffcc;
    }
    
    .widget-header {
      font-size: 19px;
      font-weight: 700;
      margin-bottom: 22px;
      color: #00ffcc;
      text-align: center;
      text-shadow: 0 0 10px rgba(0, 255, 204, 0.5);
    }
    
    .member-list {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }
    
    .member {
      display: flex;
      align-items: center;
      gap: 16px;
      background: rgba(20, 20, 40, 0.6);
      padding: 12px 16px;
      border-radius: 14px;
      transition: all 0.2s;
    }
    
    .member:hover {
      background: rgba(0, 255, 150, 0.1);
      transform: scale(1.02);
    }
    
    .avatar {
      width: 62px;
      height: 62px;
      border-radius: 50%;
      border: 3px solid #00ff9d;
      object-fit: cover;
      box-shadow: 0 0 15px rgba(0, 255, 150, 0.4);
    }
    
    .member-info {
      flex: 1;
    }
    
    .username {
      font-size: 19px;
      font-weight: 700;
      margin-bottom: 2px;
    }
    
    .username a {
      color: #ffffff;
      text-decoration: none;
      transition: color 0.2s;
    }
    
    .username a:hover {
      color: #00ffcc;
      text-shadow: 0 0 8px #00ffcc;
    }
    
    .extra {
      font-size: 13.5px;
      color: #a0a0ff;
      font-weight: 500;
    }
    
    .footer {
      text-align: center;
      margin-top: 20px;
      font-size: 12px;
      color: #7777aa;
    }
    
    .refresh-btn {
      background: #00ff9d;
      color: #0a0a0a;
      border: none;
      padding: 6px 14px;
      border-radius: 9999px;
      font-weight: 700;
      font-size: 12px;
      cursor: pointer;
      margin-top: 10px;
    }
    
    .refresh-btn:hover {
      background: #00ffcc;
    }
    
    .loading, .error {
      text-align: center;
      color: #8888bb;
      font-style: italic;
      padding: 30px 0;
    }
    
    .error { color: #ff6666; }
  </style>
</head>
<body>

  <!-- 3 Newest Members -->
  <div class="widget">
    <div class="widget-header">🌟 3 Newest Members</div>
    <div id="newest-content">
      <p class="loading">Loading newest warriors...</p>
    </div>
    <div class="footer" id="newest-footer"></div>
  </div>

  <!-- Top 3 Most Active -->
  <div class="widget">
    <div class="widget-header">🔥 Top 3 Most Active (This Week)</div>
    <div id="active-content">
      <p class="loading">Loading top fighters...</p>
    </div>
    <div class="footer" id="active-footer"></div>
  </div>

  <script>
    const clubId = "nothing-1-0";
    let refreshInterval;

    async function getPlayerAvatar(username) {
      try {
        const res = await fetch(`https://api.chess.com/pub/player/${username}`);
        if (!res.ok) throw new Error();
        const data = await res.json();
        return data.avatar || "https://www.chess.com/bundles/web/images/chesscom_logo_256x256.png";
      } catch {
        return "https://www.chess.com/bundles/web/images/chesscom_logo_256x256.png";
      }
    }

    function createMemberHTML(member, extraInfo) {
      return `
        <div class="member">
          <img src="${member.avatar}" alt="${member.username}" class="avatar">
          <div class="member-info">
            <div class="username">
              <a href="https://www.chess.com/member/${member.username}" target="_blank">${member.username}</a>
            </div>
            <div class="extra">${extraInfo}</div>
          </div>
        </div>
      `;
    }

    function updateFooter(footerId) {
      const now = new Date();
      const time = now.toLocaleTimeString('en-US', { hour: 'numeric', minute: '2-digit', hour12: true });
      document.getElementById(footerId).innerHTML = `
        Last updated: ${time} 
        <button class="refresh-btn" onclick="manualRefresh()">↻ Refresh Now</button>
      `;
    }

    async function loadWidgets() {
      try {
        const res = await fetch(`https://api.chess.com/pub/club/${clubId}/members`);
        if (!res.ok) throw new Error("Club API error");
        const data = await res.json();

        // 3 NEWEST MEMBERS
        let allMembers = [];
        ["weekly", "monthly", "all_time"].forEach(group => {
          if (data[group]) allMembers.push(...data[group]);
        });

        allMembers.sort((a, b) => b.joined - a.joined);
        const newestThree = allMembers.slice(0, 3);

        const newestDiv = document.getElementById("newest-content");
        if (newestThree.length > 0) {
          let html = '<div class="member-list">';
          for (let member of newestThree) {
            const avatar = await getPlayerAvatar(member.username);
            const joinedDate = new Date(member.joined * 1000).toLocaleDateString('en-US', {
              month: 'short', day: 'numeric', year: 'numeric'
            });
            html += createMemberHTML({username: member.username, avatar}, `Joined ${joinedDate}`);
          }
          html += '</div>';
          newestDiv.innerHTML = html;
        } else {
          newestDiv.innerHTML = `<p class="error">No members found yet.</p>`;
        }
        updateFooter("newest-footer");

        // TOP 3 MOST ACTIVE
        const activeDiv = document.getElementById("active-content");
        if (data.weekly && data.weekly.length > 0) {
          const topActive = data.weekly.slice(0, 3);
          let html = '<div class="member-list">';
          for (let member of topActive) {
            const avatar = await getPlayerAvatar(member.username);
            html += createMemberHTML({username: member.username, avatar}, "Weekly Active 🔥");
          }
          html += '</div>';
          activeDiv.innerHTML = html;
        } else {
          activeDiv.innerHTML = `<p class="error">No weekly activity data yet.<br>Check back soon!</p>`;
        }
        updateFooter("active-footer");

      } catch (err) {
        console.error(err);
        document.getElementById("newest-content").innerHTML = `<p class="error">Failed to load data.</p>`;
        document.getElementById("active-content").innerHTML = `<p class="error">Failed to load data.</p>`;
      }
    }

    function startAutoRefresh() {
      // Auto refresh every 5 minutes (300000 ms)
      if (refreshInterval) clearInterval(refreshInterval);
      refreshInterval = setInterval(() => {
        loadWidgets();
      }, 300000);   // ← Change 300000 to 600000 for 10 minutes, etc.
    }

    function manualRefresh() {
      loadWidgets();
    }

    // Start everything
    window.onload = () => {
      loadWidgets();
      startAutoRefresh();
    };
  </script>

</body>
</html>
