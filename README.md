# Dash-bord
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
const { useState, useEffect } = React;
const { BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } = Recharts;

// Put each CSV at results_XX_YY/model_comparison.csv next to index.html
const SPLITS = ['80_20', '70_30', '60_40'];
const MODELS = ['XGBoost', 'LightGBM', 'CatBoost', 'Deep Learning'];
const COLORS = ['#10b981', '#3b82f6', '#f59e0b', '#8b5cf6'];
const METRICS = { Accuracy: 'Accuracy', F1: 'F1-Score', Recall: 'Recall', Errors: 'Errors' };
const CARD = 'bg-slate-800/50 border border-slate-700/50 rounded-xl p-6';

function parseCSV(text) {
  const [head, ...lines] = text.replace(/^\uFEFF/, '').trim().split(/\r?\n/).map(l => l.split(','));
  const needed = MODELS.flatMap(m => Object.keys(METRICS).map(k => `${m} ${k}`));
  if (!lines.length || !['Failure Type', 'Positive Test Cases', ...needed].every(h => head.includes(h))) {
    throw new Error('Not a model_comparison.csv file');
  }
  return lines.map(cells => Object.fromEntries(
    head.map((h, i) => [h, h === 'Failure Type' ? cells[i] : Number(cells[i])])
  ));
}

function ModelPerformanceDashboard() {
  const [data, setData] = useState({});
  const [split, setSplit] = useState('80_20');
  const [metric, setMetric] = useState('Recall');
  const [failure, setFailure] = useState('all');
  const [error, setError] = useState('');

  useEffect(() => {
    SPLITS.forEach(async s => {
      try {
        const res = await fetch(`./results_${s}/model_comparison.csv`);
        if (!res.ok) return;
        const rows = parseCSV(await res.text());
        setData(d => ({ [s]: rows, ...d }));
      } catch {
        // File not there yet: the upload button covers it
      }
    });
  }, []);

  const upload = async (s, file) => {
    if (!file) return;
    try {
      const rows = parseCSV(await file.text());
      setData(d => ({ ...d, [s]: rows }));
      setSplit(s);
      setError('');
    } catch (e) {
      setError(e.message);
    }
  };

  const lower = metric === 'Errors';
  const percent = v => (lower ? Math.round(v * 10) / 10 : `${(v * 100).toFixed(2)}%`);
  const active = data[split] ? split : SPLITS.find(s => data[s]);
  const rows = active ? data[active] : [];
  const shown = failure === 'all' ? rows : rows.filter(r => r['Failure Type'] === failure);

  const averages = MODELS.map(m => ({
    model: m,
    value: shown.reduce((t, r) => t + r[`${m} ${metric}`], 0) / (shown.length || 1),
  }));
  const bestValue = values => (lower ? Math.min(...values) : Math.max(...values));
  const top = bestValue(averages.map(a => a.value));
  const winners = averages.filter(a => a.value === top).map(a => a.model);
  const noDetection = !lower && top === 0;

  const chartData = shown.map(r => ({
    name: r['Failure Type'],
    ...Object.fromEntries(MODELS.map(m => [m, lower ? r[`${m} ${metric}`] : +(r[`${m} ${metric}`] * 100).toFixed(2)])),
  }));

  const missed = rows
    .filter(r => MODELS.every(m => r[`${m} Recall`] === 0))
    .map(r => r['Failure Type']);

  const button = on => `py-2 px-4 rounded-lg font-medium ${on ? 'bg-emerald-500/80 text-white' : 'bg-slate-700/40 text-slate-300'}`;

  return (
    <div className="min-h-screen bg-slate-950 text-white p-4 md:p-8 space-y-6">
      <header>
        <h1 className="text-3xl md:text-5xl font-bold text-emerald-300 mb-2">Model Performance Dashboard</h1>
        <p className="text-slate-400">XGBoost, LightGBM, CatBoost and Deep Learning across five failure types (AI4I 2020)</p>
      </header>

      <div className={`${CARD} flex flex-wrap gap-4 text-sm`}>
        {SPLITS.map(s => (
          <label key={s} className="text-slate-300">
            {data[s] ? '✓ ' : ''}results_{s}
            <input type="file" accept=".csv" className="block mt-1" onChange={e => upload(s, e.target.files[0])} />
          </label>
        ))}
        {error && <p role="alert" className="text-red-400 w-full">{error}</p>}
      </div>

      {!active ? (
        <p className={CARD}>No results loaded. Run the training script, then upload a model_comparison.csv file.</p>
      ) : (
        <>
          <div className={`${CARD} flex flex-wrap gap-3`}>
            {SPLITS.filter(s => data[s]).map(s => (
              <button key={s} onClick={() => setSplit(s)} className={button(s === active)}>{s.replace('_', '/')}</button>
            ))}
            {Object.entries(METRICS).map(([key, label]) => (
              <button key={key} onClick={() => setMetric(key)} className={button(key === metric)}>{label}</button>
            ))}
            <select value={failure} onChange={e => setFailure(e.target.value)} className="bg-slate-700 rounded-lg px-4 py-2">
              <option value="all">All Failure Types</option>
              {rows.map(r => <option key={r['Failure Type']}>{r['Failure Type']}</option>)}
            </select>
          </div>

          <div className="grid md:grid-cols-2 gap-6">
            <div className={CARD}>
              <div className="text-sm text-slate-400">Best model (average {METRICS[metric]})</div>
              <div className="text-2xl font-bold text-emerald-300">{noDetection ? 'None' : winners.join(' / ')}</div>
              <div className="text-slate-400">{percent(top)}</div>
            </div>
            <div className={CARD}>
              <div className="text-sm text-slate-400">Failure types no model detects</div>
              <div className="text-2xl font-bold text-amber-300">{missed.join(', ') || 'None'}</div>
              <div className="text-slate-400">Recall = 0 for all four models</div>
            </div>
          </div>

          <div className={CARD}>
            <ResponsiveContainer width="100%" height={380}>
              <BarChart data={chartData}>
                <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
                <XAxis dataKey="name" stroke="#94a3b8" />
                <YAxis stroke="#94a3b8" domain={lower ? [0, 'auto'] : [0, 100]} />
                <Tooltip contentStyle={{ backgroundColor: '#0f172a', border: '1px solid #334155' }} />
                <Legend />
                {MODELS.map((m, i) => <Bar key={m} dataKey={m} fill={COLORS[i]} />)}
              </BarChart>
            </ResponsiveContainer>
          </div>

          <div className={`${CARD} overflow-x-auto`}>
            <table className="w-full text-sm text-center">
              <thead>
                <tr className="text-slate-300">
                  <th className="py-3 text-left">Failure Type</th>
                  <th>Test Cases</th>
                  {MODELS.map(m => <th key={m} className="px-3">{m}</th>)}
                </tr>
              </thead>
              <tbody>
                {shown.map(r => {
                  const values = MODELS.map(m => r[`${m} ${metric}`]);
                  const best = bestValue(values);
                  return (
                    <tr key={r['Failure Type']} className="border-t border-slate-700/50">
                      <td className="py-3 text-left font-mono text-emerald-300">{r['Failure Type']}</td>
                      <td>{r['Positive Test Cases']}</td>
                      {values.map((v, i) => (
                        <td key={MODELS[i]} className={v === best && (lower || v > 0) ? 'font-bold text-emerald-300' : ''}>{percent(v)}</td>
                      ))}
                    </tr>
                  );
                })}
              </tbody>
            </table>
          </div>

          <p className="text-sm text-slate-400">
            The dataset is synthetic and imbalanced, so compare Recall and F1, not only Accuracy. SMOTE is applied to RNF only.
          </p>
        </>
      )}
    </div>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(<ModelPerformanceDashboard />);
</script>
</body>
</html>
