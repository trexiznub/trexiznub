```aura width=860 height=210 link="https://github.com/trexiznub"
<div style={{
  width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter',
  display: 'flex', alignItems: 'center', position: 'relative', overflow: 'hidden',
  borderRadius: 16, border: '1px solid rgba(61,220,132,0.20)'
}}>
  <style>{`
    @keyframes drift { 0%,100% { transform: translateX(0px); opacity: 0.9; } 50% { transform: translateX(-140px); opacity: 0.6; } }
    @keyframes blink { 0%,100% { opacity: 1; } 50% { opacity: 0.25; } }
    #glow { animation: drift 14s ease-in-out infinite; }
    #dot { animation: blink 2.4s ease-in-out infinite; }
  `}</style>

  <svg width="860" height="210" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="gg" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(61,220,132,0.22)" />
        <stop offset="45%" stopColor="rgba(29,122,75,0.10)" />
        <stop offset="70%" stopColor="rgba(12,42,27,0)" />
      </radialGradient>
      <linearGradient id="line" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stopColor="rgba(61,220,132,0)" />
        <stop offset="50%" stopColor="rgba(61,220,132,0.7)" />
        <stop offset="100%" stopColor="rgba(61,220,132,0)" />
      </linearGradient>
    </defs>
    <ellipse id="glow" cx="700" cy="60" rx="300" ry="200" fill="url(#gg)" />
    <rect x="0" y="209" width="860" height="1" fill="url(#line)" />
    <circle id="dot" cx="806" cy="34" r="4" fill="#3ddc84" />
  </svg>

  <div style={{
    display: 'flex', marginLeft: 48, width: 104, height: 104, borderRadius: 52,
    border: '2px solid rgba(61,220,132,0.65)', alignItems: 'center', justifyContent: 'center'
  }}>
    <img src={github?.user?.avatarUrl ?? 'https://github.com/trexiznub.png'} width={92} height={92} style={{ borderRadius: 46 }} />
  </div>

  <div style={{ display: 'flex', flexDirection: 'column', marginLeft: 32 }}>
    <div style={{ display: 'flex', fontSize: 12, fontWeight: 600, letterSpacing: '2.5px', color: '#3ddc84' }}>@TREXIZNUB</div>
    <div style={{ display: 'flex', fontSize: 38, fontWeight: 800, color: '#eef3ef', letterSpacing: '-1px', marginTop: 6 }}>
      {github?.user?.name || 'Ujwal || TréX'}
    </div>
    <div style={{ display: 'flex', fontSize: 15, color: 'rgba(238,243,239,0.55)', marginTop: 6 }}>
      {(github?.user?.bio || 'i just do this shi for fun :)').trim()}
    </div>
    <div style={{ display: 'flex', gap: 8, marginTop: 14 }}>
      {((github && github.languages && github.languages.length > 0)
        ? github.languages.slice(0, 4).map(function (l) { return l.name; })
        : ['JavaScript', 'Python', 'CSS', 'TypeScript']
      ).map(function (tag, i) {
        return (
          <div key={tag + i} style={{
            display: 'flex', padding: '4px 12px', borderRadius: 20,
            background: 'rgba(61,220,132,0.08)', border: '1px solid rgba(61,220,132,0.28)',
            color: '#9ff0c2', fontSize: 12, fontWeight: 600
          }}>{tag}</div>
        );
      })}
    </div>
  </div>
</div>
```

```aura width=860 height=296
<div style={{
  width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter',
  display: 'flex', flexDirection: 'column', padding: 28, borderRadius: 16,
  border: '1px solid rgba(61,220,132,0.20)'
}}>
  <div style={{ display: 'flex', alignItems: 'center', marginBottom: 18 }}>
    <div style={{ display: 'flex', width: 18, height: 2, background: '#3ddc84', marginRight: 10 }} />
    <div style={{ display: 'flex', fontSize: 12, fontWeight: 600, letterSpacing: '2.5px', color: '#3ddc84' }}>FEATURED PROJECTS</div>
  </div>
  <div style={{ display: 'flex', flexWrap: 'wrap', gap: 14 }}>
    {[
      { name: 'esg-intelligence-agent', lang: 'Python', desc: 'Agentic AI that reads sustainability reports, extracts ESG disclosures and flags reporting gaps.' },
      { name: 'reverseflow-AI', lang: 'Python', desc: 'AI-powered experiment in reverse workflow generation.' },
      { name: 'RAG-Voice-Assistant', lang: 'Python', desc: 'Voice assistant playground for STT, LLM responses and TTS across OpenAI, Groq, Deepgram & Ollama.' },
      { name: 'esg-watchtower', lang: 'TypeScript', desc: 'Dashboard for monitoring ESG signals and sustainability insights.' },
    ].map(function (p) {
      return (
        <div key={p.name} style={{
          display: 'flex', flexDirection: 'column', width: 352, height: 92, padding: 16,
          borderRadius: 12, background: '#0a120d', border: '1px solid rgba(61,220,132,0.14)'
        }}>
          <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
            <div style={{ display: 'flex', fontSize: 16, fontWeight: 700, color: '#eef3ef' }}>{p.name}</div>
            <div style={{ display: 'flex', fontSize: 11, fontWeight: 600, color: '#9ff0c2', padding: '2px 10px', borderRadius: 20, background: 'rgba(61,220,132,0.10)' }}>{p.lang}</div>
          </div>
          <div style={{ display: 'flex', fontSize: 12.5, lineHeight: 1.45, color: 'rgba(238,243,239,0.55)', marginTop: 8 }}>{p.desc}</div>
        </div>
      );
    })}
  </div>
</div>
```

```aura width=860 height=22 link="https://github.com/collectioneur/readme-aura"
<div style={{ display: 'flex', justifyContent: 'center', alignItems: 'center', width: '100%', height: '100%' }}>
  <span style={{ fontSize: 11, color: 'rgba(61,220,132,0.40)', fontWeight: 500, letterSpacing: '0.4px' }}>built with readme-aura</span>
</div>
```
