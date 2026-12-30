<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Jesús Verdini — Technical Product Manager · Product Engineer" src="assets/header-light.svg" width="100%">
</picture>

I turn business needs into systems people use every day. I'm a Computer Engineer working for a group of companies in Mendoza, Argentina (internet, agribusiness, signage), where I build from scratch the tools each team needs: I sit down with whoever has the problem, write the spec, build it and stay with it until it's part of their routine.

### Featured work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/pipo508/talento-showcase"><img src="https://raw.githubusercontent.com/pipo508/talento-showcase/main/images/search.jpg" alt="Talento: search results with the résumé quotes that prove each match"></a>
<h4><a href="https://github.com/pipo508/talento-showcase">Talento</a></h4>
<p><b>The AI recruiting platform that shows its evidence.</b> Finds people from a plain-language request and backs every match with a quote from the résumé, using local models.</p>
<p><code>Node.js</code> <code>React</code> <code>pgvector</code> <code>Python</code> <code>Ollama</code></p>
<p><a href="https://github.com/pipo508/talento-showcase#demo">Watch the 50-second demo</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/pipo508/folio-showcase"><img src="https://raw.githubusercontent.com/pipo508/folio-showcase/main/images/reconciliation.jpg" alt="Folio: differences between tax records and the ERP, sorted by priority"></a>
<h4><a href="https://github.com/pipo508/folio-showcase">Folio</a></h4>
<p><b>Does your ERP match the tax records?</b> Reads supplier invoices, checks them against tax records and shows the exact error and its cause.</p>
<p><code>Node.js</code> <code>React</code> <code>PostgreSQL</code> <code>Python</code></p>
<p><a href="https://github.com/pipo508/folio-showcase#demo">Watch the 50-second demo</a></p>
</td>
</tr>
</table>

### What I've built

| The problem | What I did |
|:---|:---|
| The field operations team planned in Excel which technicians and vehicles went out on each schedule. | A scheduling engine that calculates each day's capacity. It's now part of their daily routine. |
| The call center couldn't see calls waiting in queue in real time. | A dashboard with their KPIs and a wallboard for the room's screens that refreshes every second. |
| The fleet needed to know where each vehicle stops and why. | GPS monitoring. Checking it against the official source showed that on some days almost a third of the kilometers were being lost, so I tuned the algorithm until the numbers matched. |
| Management wanted to plan and track every project in the group in one place. | A board-based platform where each project asks for more data as it moves forward, with an MCP server that lets AI agents operate it with the user's own permissions, without bypassing business rules. |

### How I work

No request reaches the code without discovery, technical validation and a spec. With the team we defined a 12-stage process for that, with document templates and checkpoints.

I use AI agents across the whole cycle: to capture meetings, write specs, code, review changes before every production release and document decisions. Anything with an external effect (an email, a deploy, a database write) goes through my review first.

In the code: strict TypeScript, layered architecture, tests against a real database, ADRs for the decisions that matter, and Conventional Commits with CI.

### Stack

**Backend** &nbsp; `Node.js` `TypeScript` `Express` `Python`  
**Frontend** &nbsp; `React` `Vite`  
**Data** &nbsp; `PostgreSQL` `Drizzle ORM` `SQL`  
**AI** &nbsp; `Claude` `OpenAI` `MCP` `n8n`  
**Infra** &nbsp; `Docker` `GitHub Actions` `Linux`

### About these repos

My work code is private to the company, so I publish showcases instead: demo, architecture and engineering decisions, with fictional data. The rest are university and personal projects from when I was learning.

---

[LinkedIn](https://www.linkedin.com/in/jesusverdini/) · [verdini.jesus@gmail.com](mailto:verdini.jesus@gmail.com)
