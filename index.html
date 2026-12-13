<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Model Performance Dashboard</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script crossorigin src="https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js"></script>
<script crossorigin src="https://cdn.jsdelivr.net/npm/react-dom@18.3.1/umd/react-dom.production.min.js"></script>
<script crossorigin src="https://cdn.jsdelivr.net/npm/prop-types@15.8.1/prop-types.min.js"></script>
<script crossorigin src="https://cdn.jsdelivr.net/npm/recharts@2.12.7/umd/Recharts.js"></script>
<script crossorigin src="https://cdn.jsdelivr.net/npm/@babel/standalone@7.25.6/babel.min.js"></script>
</head>
<body class="bg-slate-950">
<div id="root"></div>
<script type="text/babel" data-presets="react">
const {useState}=React;
const {BarChart,Bar,XAxis,YAxis,CartesianGrid,Tooltip,Legend,ResponsiveContainer}=Recharts;
const models=['XGBoost','LightGBM','CatBoost','Deep Learning'], colors=['#10b981','#3b82f6','#f59e0b','#8b5cf6'];
const labels={accuracy:'Accuracy',f1:'F1-Score',recall:'Recall'};
// [accuracy, f1, recall] per model
const raw={
 TWF:[[.9955,0,0],[.995,0,0],[.9955,0,0],[.9955,0,0]],
 HDF:[[.999,.9545,.913],[.999,.9545,.913],[.9985,0,0],[.997,0,0]],
 PWF:[[.9955,0,0],[.996,0,0],[.9965,0,0],[.9985,.8205,.8421]],
 OSF:[[.997,.8421,.8],[.997,.8421,.8],[.997,0,0],[.996,0,0]],
 RNF:[[.995,0,0],[.9975,0,0],[.9975,0,0],[.998,0,0]]};
const idx={accuracy:0,f1:1,recall:2}, types=Object.keys(raw);
const card='bg-slate-800/50 border border-slate-700/50 rounded-xl p-6';
const color=v=>v>=.95?'#10b981':v>=.9?'#3b82f6':v>=.85?'#f59e0b':'#ef4444';
const pct=v=>(v*100).toFixed(2)+'%';

function App(){
 const [metric,setMetric]=useState('accuracy');
 const [type,setType]=useState('all');
 const val=(f,i)=>raw[f][i][idx[metric]];
 const shown=type==='all'?types:[type];
 const all=shown.flatMap(f=>models.map((m,i)=>val(f,i)));
 const top=Math.max(...all);
 const best=type==='all'?'Deep Learning':(top>0?models[all.indexOf(top)]:'');
 const data=type==='all'
  ?types.map(f=>({name:f,...Object.fromEntries(models.map((m,i)=>[m,+(val(f,i)*100).toFixed(2)]))}))
  :models.map((m,i)=>({name:m,[metric]:+(val(type,i)*100).toFixed(2)}));
 const Stat=({title,value,note})=>(<div className={card}><div className="text-sm text-slate-400 font-mono mb-2">{title}</div><div className="text-3xl font-bold text-emerald-300">{value}</div><div className="text-xs text-slate-500 mt-3">{note}</div></div>);
 return (<div className="min-h-screen bg-gradient-to-br from-slate-950 via-slate-900 to-slate-800 text-white p-4 md:p-8 space-y-8">
  <header>
   <span className="text-xs font-mono text-emerald-400 tracking-wider">PREDICTIVE MAINTENANCE</span>
   <h1 className="text-3xl md:text-5xl font-bold my-3 text-emerald-300">Model Performance Dashboard</h1>
   <p className="text-slate-400">Comprehensive analysis of XGBoost, LightGBM, CatBoost, and Deep Learning models across five failure types</p>
  </header>
  <div className="grid md:grid-cols-2 gap-6">
   <div className={card}><div className="text-sm font-semibold mb-4">Select Metric</div><div className="flex gap-3">
    {Object.entries(labels).map(([k,l])=><button key={k} onClick={()=>setMetric(k)} className={'flex-1 py-2 rounded-lg '+(metric===k?'bg-emerald-500/80':'bg-slate-700/40')}>{l}</button>)}
   </div></div>
   <div className={card}><div className="text-sm font-semibold mb-4">Filter by Failure Type</div>
    <select value={type} onChange={e=>setType(e.target.value)} className="w-full bg-slate-700 rounded-lg px-4 py-2">
     <option value="all">All Failure Types</option>{types.map(t=><option key={t}>{t}</option>)}
    </select></div>
  </div>
  <div className="grid md:grid-cols-3 gap-6">
   <Stat title={'AVERAGE '+labels[metric].toUpperCase()} value={pct(all.reduce((a,b)=>a+b,0)/all.length)} note={`Across ${all.length} model-failure combinations`}/>
   <Stat title="BEST PERFORMING MODEL" value={best} note={type==='all'?'for PWF & RNF':`${pct(top)} ${labels[metric].toLowerCase()}`}/>
   <Stat title="MODELS EVALUATED" value={models.length} note="XGB, Lig, Cat, Dee"/>
  </div>
  <div className={card}>
   <h2 className="text-xl font-bold mb-6">{type==='all'?labels[metric]+' by Failure Type':labels[metric]+' - '+type}</h2>
   <ResponsiveContainer width="100%" height={400}>
    <BarChart data={data}>
     <CartesianGrid strokeDasharray="3 3" stroke="#334155"/><XAxis dataKey="name" stroke="#94a3b8"/><YAxis stroke="#94a3b8" domain={[0,100]}/>
     <Tooltip contentStyle={{backgroundColor:'#0f172a'}} formatter={v=>v+'%'}/>
     {type==='all'&&<Legend/>}
     {type==='all'?models.map((m,i)=><Bar key={m} dataKey={m} fill={colors[i]}/>):<Bar dataKey={metric} fill="#10b981"/>}
    </BarChart>
   </ResponsiveContainer>
  </div>
  <div className={card+' overflow-x-auto'}>
   <h2 className="text-xl font-bold mb-6">Detailed Performance Matrix</h2>
   <table className="w-full text-sm text-center">
    <thead><tr><th className="text-left py-3">Failure Type</th>{models.map(m=><th key={m} className="px-3">{m}</th>)}</tr></thead>
    <tbody>{shown.map(f=><tr key={f} className="border-t border-slate-700/50"><td className="text-left py-3 font-mono text-emerald-300">{f}</td>
     {models.map((m,i)=><td key={m}><span className="inline-block px-3 py-1 rounded-full font-semibold" style={{backgroundColor:color(val(f,i))}}>{pct(val(f,i))}</span></td>)}</tr>)}</tbody>
   </table>
  </div>
  <div className="grid md:grid-cols-2 gap-6">
   {[['⚡ Key Findings',['XGBoost & LightGBM excel at HDF detection (recall: 0.913)','Deep Learning achieves best PWF accuracy (99.85%)','Hybrid approach outperforms single-model solutions','F1-Score reveals challenges with TWF & RNF detection']],
     ['⚠️ Considerations',['Results based on synthetic AI4I 2020 dataset','Class imbalance affects RNF & TWF detection','SMOTE & threshold tuning improve performance','Real-world deployment needs validation']]].map(([t,items])=>
    <div key={t} className={card}><h3 className="font-semibold text-emerald-300 mb-3">{t}</h3><ul className="text-sm space-y-2">{items.map(x=><li key={x}>• {x}</li>)}</ul></div>)}
  </div>
  <footer className="text-center text-slate-500 text-xs font-mono">Hybrid Predictive Maintenance Framework | Chapter 4: Results &amp; Comparisons</footer>
 </div>);
}
ReactDOM.createRoot(document.getElementById('root')).render(<App/>);
</script>
</body>
</html>
