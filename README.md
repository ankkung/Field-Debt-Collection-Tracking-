export default function Success({ title, sub, onGoHome }) {
  return (
    <div style={{ padding: '40px 24px', display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', minHeight: 600, textAlign: 'center', animation: 'fcp-rise .3s ease' }}>
      <div style={{ width: 88, height: 88, borderRadius: '50%', background: 'var(--kbao-green-100)', display: 'grid', placeItems: 'center', marginBottom: 20 }}>
        <div style={{ width: 60, height: 60, borderRadius: '50%', background: 'var(--kbao-green)', display: 'grid', placeItems: 'center', color: '#fff', fontSize: 32 }}>✓</div>
      </div>
      <div style={{ fontFamily: 'var(--font-display)', fontWeight: 700, fontSize: 22 }}>{title}</div>
      <div style={{ fontSize: 14, color: 'var(--ink-500)', marginTop: 6, maxWidth: 260 }}>{sub}</div>
      <button onClick={onGoHome} className="fcp-tap" style={{ marginTop: 28, background: 'var(--kbao-green)', color: '#fff', border: 'none', borderRadius: 12, padding: '13px 32px', fontFamily: 'var(--font-th-desktop)', fontWeight: 700, fontSize: 15, cursor: 'pointer' }}>กลับหน้าหลัก</button>
    </div>
  );
}
