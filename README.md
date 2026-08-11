# Calcy
For calculating 
root{
  --bg:#0f1724;
  --panel:#0b1220;
  --accent:#3b82f6;
  --btn:#1f2937;
  --btn-operator:#111827;
  --text:#e6eef8;
  --muted:#9aa8bf;
  --radius:12px;
}

*{box-sizing:border-box;font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial}
html,body{height:100%;margin:0;background:linear-gradient(180deg,#071028 0%, #071022 100%);color:var(--text);display:flex;align-items:center;justify-content:center;padding:20px}

.calculator{
  width:340px;
  max-width:100%;
  background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));
  border-radius:var(--radius);
  padding:16px;
  box-shadow: 0 8px 30px rgba(2,6,23,0.6);
}

.display{
  background:var(--panel);
  padding:18px;
  border-radius:10px;
  font-size:28px;
  text-align:right;
  color:var(--text);
  min-height:56px;
  display:flex;
  align-items:center;
  justify-content:flex-end;
  margin-bottom:12px;
  word-break:break-all;
}

.keys{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:10px;
}

.btn{
  background:var(--btn);
  color:var(--text);
  border:0;
  padding:14px;
  border-radius:10px;
  font-size:18px;
  cursor:pointer;
  transition:transform .06s ease, box-shadow .06s;
  user-select:none;
  box-shadow:*
