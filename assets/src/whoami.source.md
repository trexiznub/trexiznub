```aura width=390 height=400
<div style={{
  width: '100%', height: '100%', background: '#050806', fontFamily: 'Inter',
  display: 'flex', flexDirection: 'column', borderRadius: 16, overflow: 'hidden',
  border: '1px solid rgba(61,220,132,0.25)'
}}>
  <style>{`
    @keyframes blink { 0%,49% { opacity: 1; } 50%,100% { opacity: 0; } }
    #cursor { animation: blink 1.1s step-end infinite; }
  `}</style>
  <div style={{ display: 'flex', alignItems: 'center', height: 40, padding: '0 16px', background: '#0a120d', borderBottom: '1px solid rgba(61,220,132,0.15)' }}>
    <div style={{ display: 'flex', width: 11, height: 11, borderRadius: 6, background: '#ff5f57', marginRight: 7 }} />
    <div style={{ display: 'flex', width: 11, height: 11, borderRadius: 6, background: '#febc2e', marginRight: 7 }} />
    <div style={{ display: 'flex', width: 11, height: 11, borderRadius: 6, background: '#28c840', marginRight: 16 }} />
    <div style={{ display: 'flex', fontSize: 12, color: 'rgba(238,243,239,0.55)' }}>ujwal.js</div>
  </div>
  <div style={{ display: 'flex', flexDirection: 'column', padding: '20px 22px', fontSize: 14.5, lineHeight: 1.75 }}>
    {[
      [['#c38bff','const '],['#eef3ef','ujwal '],['rgba(238,243,239,0.5)','= {']],
      [['#9ff0c2','  role'],['rgba(238,243,239,0.5)',': '],['#3ddc84','"MBA · Sustainability"'],['rgba(238,243,239,0.5)',',']],
      [['#9ff0c2','  degree'],['rgba(238,243,239,0.5)',': '],['#3ddc84','"B.Tech CSE (AI & ML)"'],['rgba(238,243,239,0.5)',',']],
      [['#9ff0c2','  base'],['rgba(238,243,239,0.5)',': '],['#3ddc84','"Pune, India"'],['rgba(238,243,239,0.5)',',']],
      [['#9ff0c2','  stack'],['rgba(238,243,239,0.5)',': [']],
      [['#3ddc84','    "Python"'],['rgba(238,243,239,0.5)',', '],['#3ddc84','"LLMs"'],['rgba(238,243,239,0.5)',',']],
      [['#3ddc84','    "RAG"'],['rgba(238,243,239,0.5)',', '],['#3ddc84','"Power BI"']],
      [['rgba(238,243,239,0.5)','  ],']],
      [['#9ff0c2','  rides'],['rgba(238,243,239,0.5)',': '],['#3ddc84','"Interceptor 650"'],['rgba(238,243,239,0.5)',',']],
      [['#9ff0c2','  mission'],['rgba(238,243,239,0.5)',':']],
      [['#3ddc84','    "tech for a greener tomorrow"']],
      [['rgba(238,243,239,0.5)','};']],
    ].map(function (line, i) {
      return (
        <div key={i} style={{ display: 'flex', whiteSpace: 'pre' }}>
          <div style={{ display: 'flex', width: 26, color: 'rgba(61,220,132,0.28)', fontSize: 12 }}>{String(i + 1)}</div>
          {line.map(function (t, j) { return <span key={j} style={{ color: t[0], whiteSpace: 'pre' }}>{t[1]}</span>; })}
        </div>
      );
    })}
  </div>
  <svg width="390" height="400" style={{ position: 'absolute', top: 0, left: 0 }}>
    <rect id="cursor" x="62" y="352" width="9" height="18" fill="#3ddc84" />
  </svg>
</div>
```
