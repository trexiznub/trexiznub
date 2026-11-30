<!--
  Edit THIS file, not README.md. The "Generate README" Action rebuilds README.md from it.
  Layout inspired by github.com/Glauedson/Glauedson (used with the author's permission).
  The code card next to "Who Am I?" is a static file: assets/whoami.svg (source in assets/src/).
-->

```aura width=860 height=240 link="https://trexiznub.github.io/therealsmportfolio/"
<div style={{
  width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter',
  display: 'flex', alignItems: 'center', position: 'relative', overflow: 'hidden', borderRadius: 16
}}>
  <style>{`
    @keyframes drift { 0%,100% { transform: translateX(0px); opacity: 0.9; } 50% { transform: translateX(-60px); opacity: 0.55; } }
    @keyframes blink { 0%,100% { opacity: 1; } 50% { opacity: 0.25; } }
    #glow { animation: drift 12s ease-in-out infinite; }
    #dot { animation: blink 2.4s ease-in-out infinite; }
  `}</style>
  <svg width="860" height="240" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="gg" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(61,220,132,0.45)" />
        <stop offset="50%" stopColor="rgba(29,122,75,0.18)" />
        <stop offset="75%" stopColor="rgba(12,42,27,0)" />
      </radialGradient>
    </defs>
    <polygon points="560,0 860,0 860,240 470,240" fill="#3ddc84" />
    <polygon points="530,0 548,0 458,240 440,240" fill="#3ddc84" opacity="0.5" />
    <ellipse id="glow" cx="300" cy="120" rx="360" ry="200" fill="url(#gg)" opacity="0.5" />
    <g transform="translate(48 78) scale(1.5)"><path d="M24.2 58.6L24.2 58.6Q18.0 58.6 13.6 56.3Q9.1 54.1 6.8 49.9Q4.5 45.6 4.5 39.9L4.5 39.9L4.5 7.2L14.0 7.2L14.0 40.2Q14.0 44.8 16.6 47.4Q19.2 50.1 24.2 50.1L24.2 50.1Q29.2 50.1 31.8 47.4Q34.4 44.8 34.4 40.2L34.4 40.2L34.4 7.2L43.9 7.2L43.9 39.9Q43.9 45.6 41.6 49.9Q39.2 54.1 34.8 56.3Q30.4 58.6 24.2 58.6ZM66.6 58.6L66.6 58.6Q58.8 58.6 54.3 54.4Q49.7 50.1 49.7 42.5L49.7 42.5L49.7 37.7L59.2 37.7L59.2 42.5Q59.2 45.9 61.1 47.8Q62.9 49.7 66.3 49.7L66.3 49.7Q69.5 49.7 71.3 47.8Q73.0 45.9 73.0 42.5L73.0 42.5L73.0 15.8L64.4 15.8L64.4 7.2L88.3 7.2L88.3 15.8L82.5 15.8L82.5 42.5Q82.5 50.3 78.3 54.5Q74.0 58.6 66.6 58.6ZM115.5 57.6L99.1 57.6L92.5 7.2L101.9 7.2L106.8 51.0L108.1 51.0L114.4 7.2L130.8 7.2L137.2 51.0L138.5 51.0L143.4 7.2L152.8 7.2L146.2 57.6L129.8 57.6L123.3 12.8L122.0 12.8L115.5 57.6ZM163.8 57.6L154.0 57.6L167.2 7.2L183.8 7.2L197.0 57.6L187.2 57.6L184.5 46.5L166.5 46.5L163.8 57.6ZM174.8 13.2L168.7 37.7L182.3 37.7L176.1 13.2L174.8 13.2ZM234.6 57.6L202.1 57.6L202.1 7.2L211.6 7.2L211.6 49.0L234.6 49.0L234.6 57.6Z" fill="#eef3ef" /></g>
    <circle id="dot" cx="58" cy="62" r="5" fill="#3ddc84" />
  </svg>

  <div style={{ display: 'flex', flexDirection: 'column', position: 'absolute', left: 48, top: 50 }}>
    <div style={{ display: 'flex', fontSize: 12, fontWeight: 700, letterSpacing: '3px', color: '#3ddc84', marginLeft: 22 }}>OPEN TO INTERNSHIPS & FULL-TIME ROLES</div>
    {/* Name drawn as vector shapes in Space Grotesk Bold (assets/fonts). To change it, regenerate the paths. */}
    <div style={{ display: 'flex', alignItems: 'flex-end', marginTop: 10 }}>
      <div style={{ display: 'flex', width: 352, height: 90 }} />
      <div style={{ display: 'flex', fontSize: 44, marginLeft: 14, marginBottom: 4 }}>🦖</div>
    </div>
    <div style={{ display: 'flex', fontSize: 13, fontWeight: 700, letterSpacing: '2.5px', color: 'rgba(238,243,239,0.55)', marginTop: 10 }}>SUSTAINABILITY · AI · STRATEGY</div>
  </div>

  <div style={{
    display: 'flex', position: 'absolute', right: 70, top: 30, width: 180, height: 180, borderRadius: 90,
    background: '#050806', alignItems: 'center', justifyContent: 'center'
  }}>
    <img src={github?.user?.avatarUrl ?? 'https://github.com/trexiznub.png'} width={166} height={166} style={{ borderRadius: 83 }} />
  </div>
</div>
```

<div align="center">
  <a href="https://github.com/trexiznub?tab=followers"><img alt="Followers" src="https://img.shields.io/github/followers/trexiznub?style=for-the-badge&logo=github&logoColor=050806&label=Followers&labelColor=3ddc84&color=0a120d" /></a>
  <a href="https://github.com/trexiznub?tab=repositories"><img alt="Stars" src="https://img.shields.io/github/stars/trexiznub?affiliations=OWNER&style=for-the-badge&logo=github&logoColor=050806&label=Stars&labelColor=3ddc84&color=0a120d" /></a>
  <a href="https://trexiznub.github.io/therealsmportfolio/"><img alt="Based in" src="https://img.shields.io/badge/Based_in-Pune,_India-0a120d?style=for-the-badge&labelColor=3ddc84" /></a>
</div>

<br/>

<img src="./assets/whoami.svg" width="390" align="left" alt="ujwal.js" />

<div align="center">

**Who Am I?**

</div>

<div align="justify">

I'm an **MBA candidate in Sustainability Management** at `Symbiosis Institute of International Business (SIIB), Pune`, with a **B.Tech in Computer Science (AI & ML)**. My work sits where **technology, business and sustainability** meet: I build **AI and data tools** for **energy, ESG and supply chains**.

Before the MBA I coordinated **20+ technicians** on **wind-farm field operations** for clients like **GE Vernova, JSW and Sembcorp**, built **Power BI dashboards** from **6,000+ customer records**, and closed **B2B training deals** in the **Dubai market**.

These days I'm building **agentic AI** and **RAG** systems. With Team BugFixers I took `ReverseFlow AI` to the **SAP Hackfest 2026 Grand Finale** and placed **first runner up** 🏆. Off the clock, I ride a **Himalayan 450** and an **Interceptor 650** and film it on **UJ Moto**.

</div>

<br clear="left"/>
<br/>

<div align="center">
  <strong>You can click here</strong>
  <br/>
  <a href="https://trexiznub.github.io/therealsmportfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-3ddc84?style=for-the-badge&logo=googlechrome&logoColor=050806&labelColor=3ddc84" /></a>
  <a href="https://www.linkedin.com/in/ujwal-raj-k-p"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-3ddc84?style=for-the-badge&logo=linkedin&logoColor=050806" /></a>
  <a href="mailto:ujwalraj3103@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-3ddc84?style=for-the-badge&logo=gmail&logoColor=050806" /></a>
  <a href="https://www.youtube.com/@ujmoto3230"><img alt="YouTube" src="https://img.shields.io/badge/UJ_Moto-3ddc84?style=for-the-badge&logo=youtube&logoColor=050806" /></a>
</div>

<br/>

> [!TIP]
>
> **Tech for a greener tomorrow.**
>
> From wind-farm floors to boardroom dashboards, I use **data** and **AI** on real business and environmental problems.

<br/>

```aura width=860 height=56
<div style={{ width: '100%', height: '100%', display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', width: 28, height: 2, background: '#3ddc84', marginRight: 14 }} />
  <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, letterSpacing: '5px', color: '#3ddc84' }}>MY CONTRIBUTIONS</div>
  <div style={{ display: 'flex', width: 28, height: 2, background: '#3ddc84', marginLeft: 14 }} />
</div>
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/trexiznub/trexiznub/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/trexiznub/trexiznub/output/snake-light.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/trexiznub/trexiznub/output/snake-dark.svg" />
</picture>

<br/>
<br/>

<table align="center">
  <tr>
    <td valign="top" width="45%">

```aura width=400 height=56
<div style={{ width: '100%', height: '100%', display: 'flex', alignItems: 'center', fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', width: 28, height: 2, background: '#3ddc84', marginRight: 14 }} />
  <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, letterSpacing: '5px', color: '#3ddc84' }}>TECH STACK</div>
</div>
```

<img src="https://skillicons.dev/icons?i=py,js,ts,html,css,java&theme=dark" /><br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,fastapi,tailwind,threejs&theme=dark" /><br/>
<img src="https://skillicons.dev/icons?i=sklearn,git,github,vscode,vercel,figma&theme=dark" />

  </td>
    <td valign="top" width="55%">

```aura width=440 height=176
<div style={{
  width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter', borderRadius: 14,
  border: '1px solid rgba(61,220,132,0.25)', display: 'flex', flexDirection: 'column', padding: 22
}}>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'space-between' }}>
    <div style={{ display: 'flex', fontSize: 12, fontWeight: 700, letterSpacing: '2.5px', color: '#3ddc84' }}>GITHUB STATS</div>
    <div style={{ display: 'flex', fontSize: 12, color: 'rgba(238,243,239,0.45)' }}>@trexiznub</div>
  </div>
  <div style={{ display: 'flex', flexWrap: 'wrap', marginTop: 14, gap: 12 }}>
    {[
      ['Commits', github?.stats?.totalCommits],
      ['Repositories', github?.stats?.totalRepos],
      ['Stars earned', github?.stats?.totalStars],
      ['Followers', github?.user?.followers],
    ].map(function (s) {
      return (
        <div key={s[0]} style={{
          display: 'flex', flexDirection: 'column', width: 190, height: 50, padding: '6px 14px',
          borderRadius: 10, background: '#0a120d', border: '1px solid rgba(61,220,132,0.12)'
        }}>
          <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, color: '#eef3ef' }}>{String(s[1] ?? 0)}</div>
          <div style={{ display: 'flex', fontSize: 11, color: 'rgba(238,243,239,0.5)' }}>{s[0]}</div>
        </div>
      );
    })}
  </div>
</div>
```

<img alt="GitHub streak" src="https://streak-stats.demolab.com?user=trexiznub&theme=dark&background=050806&border=1f3d2b&ring=3ddc84&fire=3ddc84&currStreakNum=eef3ef&sideNums=eef3ef&currStreakLabel=3ddc84&sideLabels=9ff0c2&dates=8aa597&stroke=1f3d2b&card_width=440&hide_border=false" />

  </td>
  </tr>
</table>

<br/>

```aura width=860 height=56
<div style={{ width: '100%', height: '100%', display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: 'Inter' }}>
  <div style={{ display: 'flex', width: 28, height: 2, background: '#3ddc84', marginRight: 14 }} />
  <div style={{ display: 'flex', fontSize: 22, fontWeight: 700, letterSpacing: '5px', color: '#3ddc84' }}>FEATURED WORK</div>
  <div style={{ display: 'flex', width: 28, height: 2, background: '#3ddc84', marginLeft: 14 }} />
</div>
```

```aura width=410 height=150 link="https://trexiznub.github.io/reverseflow-AI/" inline align=center
<div style={{ width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter', borderRadius: 14, border: '1px solid rgba(61,220,132,0.25)', display: 'flex', flexDirection: 'column', padding: 20 }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 18, fontWeight: 700, color: '#eef3ef' }}>ReverseFlow AI</div>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#050806', background: '#3ddc84', padding: '3px 10px', borderRadius: 20 }}>🏆 SAP HACKFEST 2026</div>
  </div>
  <div style={{ display: 'flex', fontSize: 13, lineHeight: 1.5, color: 'rgba(238,243,239,0.6)', marginTop: 10 }}>Six AI agents run a returns control tower for festive fashion e-commerce. First runner up at the Grand Finale.</div>
  <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, letterSpacing: '1.5px', color: '#9ff0c2', marginTop: 'auto' }}>NEXT.JS · FASTAPI · AGENTIC AI</div>
</div>
```
```aura width=410 height=150 link="https://trexiznub.github.io/flowsense-AI/" inline align=center
<div style={{ width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter', borderRadius: 14, border: '1px solid rgba(61,220,132,0.25)', display: 'flex', flexDirection: 'column', padding: 20 }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 18, fontWeight: 700, color: '#eef3ef' }}>FlowSense AI</div>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#9ff0c2', background: 'rgba(61,220,132,0.12)', padding: '3px 10px', borderRadius: 20 }}>SUSTAINX 2026</div>
  </div>
  <div style={{ display: 'flex', fontSize: 13, lineHeight: 1.5, color: 'rgba(238,243,239,0.6)', marginTop: 10 }}>Turns a rainfall forecast into a flood-risk plan for Gurugram, scoring 69 locations in the browser.</div>
  <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, letterSpacing: '1.5px', color: '#9ff0c2', marginTop: 'auto' }}>PYTHON · ML · WEBGL · PWA</div>
</div>
```
```aura width=410 height=150 link="https://trexiznub.github.io/esg-intelligence-agent/" inline align=center
<div style={{ width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter', borderRadius: 14, border: '1px solid rgba(61,220,132,0.25)', display: 'flex', flexDirection: 'column', padding: 20 }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 18, fontWeight: 700, color: '#eef3ef' }}>ESG Intelligence Agent</div>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#9ff0c2', background: 'rgba(61,220,132,0.12)', padding: '3px 10px', borderRadius: 20 }}>LIVE DEMO</div>
  </div>
  <div style={{ display: 'flex', fontSize: 13, lineHeight: 1.5, color: 'rgba(238,243,239,0.6)', marginTop: 10 }}>Pulls ESG metrics out of BRSR and annual reports, with exact quotes checked against the source PDF.</div>
  <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, letterSpacing: '1.5px', color: '#9ff0c2', marginTop: 'auto' }}>PYTHON · LLMS · RAG · NLP</div>
</div>
```
```aura width=410 height=150 link="https://github.com/trexiznub/RAG-Voice-Assistant-" inline align=center
<div style={{ width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter', borderRadius: 14, border: '1px solid rgba(61,220,132,0.25)', display: 'flex', flexDirection: 'column', padding: 20 }}>
  <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
    <div style={{ display: 'flex', fontSize: 18, fontWeight: 700, color: '#eef3ef' }}>SPARK AI</div>
    <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: '#9ff0c2', background: 'rgba(61,220,132,0.12)', padding: '3px 10px', borderRadius: 20 }}>VOICE · RAG</div>
  </div>
  <div style={{ display: 'flex', fontSize: 13, lineHeight: 1.5, color: 'rgba(238,243,239,0.6)', marginTop: 10 }}>A voice assistant that retrieves the right information before it answers, so replies stay grounded.</div>
  <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, letterSpacing: '1.5px', color: '#9ff0c2', marginTop: 'auto' }}>PYTHON · STREAMLIT · LLMS</div>
</div>
```
