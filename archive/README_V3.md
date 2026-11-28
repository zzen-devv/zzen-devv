<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7AB8E8,50:90C8F4,100:B0D8FF&height=200&section=header&text=Zen&fontSize=60&fontColor=FFFFFF&fontAlignY=38&desc=Junior%20Backend%20Developer%20%7C%20Serverless%20APIs%20%26%20PostgreSQL&descAlignY=58&descSize=15&descColor=E4F4FF" width="100%"/>

<br/>

<div align="center">

![whoami](https://img.shields.io/badge/whoami-junior%20backend%20developer-C8E4FF?style=for-the-badge&labelColor=5898C8)

![focus](https://img.shields.io/badge/focus-serverless%20APIs%20%C2%B7%20PostgreSQL%20%C2%B7%20game%20server%20logic-C8EEDD?style=for-the-badge&labelColor=5898C8)

![philosophy](https://img.shields.io/badge/philosophy-understand%20before%20you%20optimize-DDD0FF?style=for-the-badge&labelColor=5898C8)

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Building&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

![](https://img.shields.io/badge/PROJECT__01-Reservation%20%26%20Payment%20Platform-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-JavaScript%20%C2%B7%20Supabase%20%C2%B7%20Vercel%20Functions-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Scope-booking%2C%20payment%20confirm%20%26%20refund%2C%20notifications-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-In%20development-FFE0CC?style=flat&labelColor=D4906A)
![](https://img.shields.io/badge/Visibility-Private-E4ECF4?style=flat&labelColor=8AA0B4)

<br/>

![](https://img.shields.io/badge/PROJECT__02-Operations%20Console-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-JavaScript%20%C2%B7%20Supabase%20%C2%B7%20Vercel%20Functions-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Scope-reservations%2C%20calendar%2C%20pricing%2C%20channel%20inventory%20sync-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-In%20development-FFE0CC?style=flat&labelColor=D4906A)
![](https://img.shields.io/badge/Visibility-Private-E4ECF4?style=flat&labelColor=8AA0B4)

<br/>

![](https://img.shields.io/badge/PROJECT__03-Roblox%20Adventure%20Game-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-Luau%20%C2%B7%20Rojo%20%C2%B7%20Selene%20%C2%B7%20StyLua-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Scope-server--authoritative%20game%20logic%2C%20player%20data%20service-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-In%20development-FFE0CC?style=flat&labelColor=D4906A)
![](https://img.shields.io/badge/Visibility-Private-E4ECF4?style=flat&labelColor=8AA0B4)

<br/>

**Public repositories**

[![tetris-game](https://img.shields.io/badge/tetris--game-React%20single--file%20Tetris-C8EEDD?style=flat&labelColor=5A9078)](https://github.com/zzen-devv/tetris-game)
[![teum](https://img.shields.io/badge/teum-meeting%20scheduling%20prototype-C8EEDD?style=flat&labelColor=5A9078)](https://github.com/zzen-devv/teum)
[![study-notes](https://img.shields.io/badge/study--notes-IT%20study%20notes-C8EEDD?style=flat&labelColor=5A9078)](https://github.com/zzen-devv/study-notes)

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Engineering&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

- **Payments**: the confirm endpoint checks the amount against the stored reservation instead of trusting the browser, sends an idempotency key to the gateway, and cancels the payment if the reservation update fails afterwards.
- **Notifications**: each message is recorded before sending to block duplicates, is limited to a 30-minute window after the triggering event, and manual sends require a permission level checked in the database.
- **Inventory sync**: database triggers queue changed stay-and-date rows, a batched sender pushes remaining availability to a channel manager with a retry cap, and every result is logged per channel.
- **Schema**: 27 versioned SQL migrations; payment state changes, hold expiry, inventory reads and permission checks run as database functions called through RPC.
- **Delivery**: static build and check scripts, serverless functions on Vercel, security headers and a Content-Security-Policy set in deployment config.
- **Game server**: project rules keep items, rewards and saves server-decided, route every remote call through a validated, rate-limited wrapper, and require strict typing with Selene and StyLua.

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Stack&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

**Languages**

![JavaScript](https://img.shields.io/badge/JavaScript-FFF8CC?style=flat&logo=javascript&logoColor=907820)
![SQL](https://img.shields.io/badge/SQL-D8ECFF?style=flat&logo=postgresql&logoColor=4A7FA8)
![Luau](https://img.shields.io/badge/Luau-C8E4FF?style=flat&logo=lua&logoColor=305090)
![HTML](https://img.shields.io/badge/HTML-FFE0CC?style=flat&logoColor=A06030)
![CSS](https://img.shields.io/badge/CSS-C8E4FF?style=flat&logoColor=305090)

**Runtime & Frontend**

![Node.js](https://img.shields.io/badge/Node.js-C8EEDD?style=flat&logo=node.js&logoColor=2D7050)
![React](https://img.shields.io/badge/React-C8E4FF?style=flat&logo=react&logoColor=305090)

**Backend & Data**

![Supabase](https://img.shields.io/badge/Supabase-C8EEDD?style=flat&logo=supabase&logoColor=2D7050)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-D8ECFF?style=flat&logo=postgresql&logoColor=4A7FA8)
![REST](https://img.shields.io/badge/REST%20%26%20RPC-DDD0FF?style=flat&logoColor=7060A8)

**Deployment**

![Vercel](https://img.shields.io/badge/Vercel%20Functions-E4ECF4?style=flat&logo=vercel&logoColor=4A5A6A)

**External APIs**

![Payments](https://img.shields.io/badge/Payment%20gateway-FFE0CC?style=flat&logoColor=A06030)
![Messaging](https://img.shields.io/badge/SMS%20%26%20Alimtalk-FFF8CC?style=flat&logoColor=907820)
![Channel](https://img.shields.io/badge/Channel%20manager-DDD0FF?style=flat&logoColor=7060A8)

**Game tooling**

![Roblox Studio](https://img.shields.io/badge/Roblox%20Studio-C8E4FF?style=flat&logo=roblox&logoColor=305090)
![Rojo](https://img.shields.io/badge/Rojo-D8ECFF?style=flat&logoColor=4A7FA8)
![Selene](https://img.shields.io/badge/Selene-C8EEDD?style=flat&logoColor=2D7050)
![StyLua](https://img.shields.io/badge/StyLua-FFE0CC?style=flat&logoColor=A06030)

**Tools**

![Git](https://img.shields.io/badge/Git-FFE0CC?style=flat&logo=git&logoColor=A06030)
![GitHub](https://img.shields.io/badge/GitHub-D8ECFF?style=flat&logo=github&logoColor=4A7FA8)
![Claude Code](https://img.shields.io/badge/Claude%20Code-DDD0FF?style=flat&logo=claude&logoColor=7060A8)

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Learning&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

Not yet used in the projects above.

**Languages**

![Python](https://img.shields.io/badge/Python-DDD0FF?style=flat&logo=python&logoColor=7060A8)
![Java](https://img.shields.io/badge/Java-FFE0CC?style=flat&logo=openjdk&logoColor=A06030)
![TypeScript](https://img.shields.io/badge/TypeScript-C8E4FF?style=flat&logo=typescript&logoColor=305090)

**Frameworks**

![FastAPI](https://img.shields.io/badge/FastAPI-C8EEDD?style=flat&logo=fastapi&logoColor=2D7050)
![Spring](https://img.shields.io/badge/Spring-C8EEDD?style=flat&logo=spring&logoColor=2D7050)

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-FFE0CC?style=flat&logo=amazonaws&logoColor=A06030)
![Docker](https://img.shields.io/badge/Docker-C8E4FF?style=flat&logo=docker&logoColor=305090)
![Kubernetes](https://img.shields.io/badge/Kubernetes-D8ECFF?style=flat&logo=kubernetes&logoColor=4A7FA8)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-D8ECFF?style=flat&logo=githubactions&logoColor=4A7FA8)

**Data & AI**

![Data Engineering](https://img.shields.io/badge/Data%20Engineering-C8EEDD?style=flat&logoColor=2D7050)
![AI](https://img.shields.io/badge/AI-DDD0FF?style=flat&logoColor=7060A8)

**Tools**

![VS Code](https://img.shields.io/badge/VS%20Code-C8E4FF?style=flat&logo=visualstudiocode&logoColor=305090)
![Postman](https://img.shields.io/badge/Postman-FFE0CC?style=flat&logo=postman&logoColor=A06030)

<br/>

**Planned practice projects**

![](https://img.shields.io/badge/PRACTICE__01-FastAPI%20REST%20Backend-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-Python%20%C2%B7%20FastAPI-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Goal-Auth%2C%20CRUD%2C%20DB%20design-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-Learning-FFE0CC?style=flat&labelColor=D4906A)

<br/>

![](https://img.shields.io/badge/PRACTICE__02-Cloud%20Deployment%20Pipeline-DDD0FF?style=for-the-badge&labelColor=7AB8E8)

![](https://img.shields.io/badge/Stack-AWS%20%C2%B7%20Docker%20%C2%B7%20GitHub%20Actions-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Goal-CI%2FCD%2C%20containerization-C8E4FF?style=flat&labelColor=90C8F4)
![](https://img.shields.io/badge/Status-Planning-C8EEDD?style=flat&labelColor=5A9078)

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Stats&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

<div align="center">

<img src="https://streak-stats.demolab.com/?user=zzen-devv&background=F4F9FF&border=B8D8F0&ring=7AB8E8&fire=FFD4B8&currStreakLabel=4A7FA8&sideLabels=6A90A8&dates=8AAAC4&currStreakNum=4A7FA8&sideNums=4A7FA8&stroke=B8D8F0" height="165"/>

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:90C8F4,50:7AB8E8,100:5898C8&height=4" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:7AB8E8,100:90C8F4&height=78&text=Contact&fontSize=30&fontColor=FFFFFF&fontAlignY=58&fontAlign=50" width="100%"/>

<br/>

<div align="center">

[![Gmail](https://img.shields.io/badge/zzen.devv%40gmail.com-FFE0CC?style=flat&logo=gmail&logoColor=A06030)](mailto:zzen.devv@gmail.com)
&nbsp;
[![GitHub](https://img.shields.io/badge/@zzen--devv-C8E4FF?style=flat&logo=github&logoColor=4A7FA8)](https://github.com/zzen-devv)

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5898C8,50:7AB8E8,100:90C8F4&height=100&section=footer" width="100%"/>
