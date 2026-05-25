# CALCULADORA-INVERSION-INMOBILIARIA
Calculadora para evaluar una inversion inmobiliaria en Paraguay
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calculadora de Inversión Inmobiliaria · Paraguay · BLINDESA S.A.</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@3.0.0/tabler-icons.min.css">
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#F4F7FB;color:#1C2B3A;min-height:100vh}
  :root{--navy:#0D2137;--blue:#1A4B7A;--gold:#C8A84B;--gold-l:#F0D98A;--green:#1B6B3A;--green-l:#E8F5EE;--red:#B71C1C;--border:#D4DCE8;--bg:#F4F7FB;--card:#FFFFFF;--gray:#5A6A7A;--accent-bg:#FDF8ED}

  .page-wrap{max-width:960px;margin:0 auto;padding:20px 16px 40px}

  .site-header{background:var(--navy);border-radius:12px;padding:20px 28px 16px;margin-bottom:16px}
  .site-header-top{display:flex;align-items:flex-start;justify-content:space-between;gap:12px;flex-wrap:wrap}
  .brand{font-size:11px;font-weight:600;color:#8FB3D0;letter-spacing:.1em;text-transform:uppercase;margin-bottom:4px}
  .site-title{font-size:22px;font-weight:700;color:#fff;letter-spacing:-.01em}
  .site-sub{font-size:13px;color:#8FB3D0;margin-top:2px}
  .gold-bar{height:2px;background:var(--gold);border-radius:1px;margin-top:14px}
  .cdi-badge{display:inline-flex;align-items:center;gap:5px;background:#0F4A2A;border:1px solid #2E7D32;border-radius:6px;padding:5px 12px;font-size:11px;font-weight:600;color:#81C784}

  .kpi-strip{display:grid;grid-template-columns:repeat(5,1fr);gap:10px;margin-bottom:16px}
  .kpi{background:var(--card);border:1px solid var(--border);border-radius:8px;padding:12px 10px;text-align:center}
  .kpi-label{font-size:10px;font-weight:600;color:var(--gray);letter-spacing:.05em;text-transform:uppercase;margin-bottom:4px}
  .kpi-val{font-size:20px;font-weight:700;color:var(--navy);line-height:1}
  .kpi-sub{font-size:10px;color:var(--gray);margin-top:3px}
  .kpi.gold{background:var(--accent-bg);border-color:#E8D68A}
  .kpi.gold .kpi-val{color:#7A5B10;font-size:22px}
  .kpi.teal{background:#E1F5EE;border-color:#5DCAA5}
  .kpi.teal .kpi-val{color:#085041;font-size:22px}

  .main-grid{display:grid;grid-template-columns:230px 1fr;gap:16px}

  .panel{background:var(--card);border:1px solid var(--border);border-radius:12px;padding:16px;margin-bottom:14px}
  .panel-title{font-size:11px;font-weight:700;color:var(--gray);letter-spacing:.06em;text-transform:uppercase;margin-bottom:14px;display:flex;align-items:center;gap:6px}

  .sl-row{margin-bottom:14px}
  .sl-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px}
  .sl-label{font-size:12px;color:var(--gray)}
  .sl-val{font-size:13px;font-weight:700;color:var(--navy)}
  .sl-hint{font-size:10px;color:#8FB0C8;margin-top:3px}
  input[type=range]{width:100%;height:4px;-webkit-appearance:none;appearance:none;background:var(--border);border-radius:2px;outline:none;cursor:pointer}
  input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:16px;height:16px;border-radius:50%;background:var(--gold);border:2px solid #fff;box-shadow:0 1px 4px rgba(0,0,0,.2);cursor:pointer}
  input[type=range]::-moz-range-thumb{width:16px;height:16px;border-radius:50%;background:var(--gold);border:2px solid #fff;cursor:pointer}

  .tabs{display:flex;gap:4px;margin-bottom:12px;background:#EEF1F6;border-radius:8px;padding:4px}
  .tab{flex:1;padding:7px 6px;font-size:11px;font-weight:700;border:none;border-radius:6px;cursor:pointer;background:transparent;color:var(--gray);transition:all .15s;letter-spacing:.02em}
  .tab.active{background:var(--navy);color:#fff;box-shadow:0 1px 4px rgba(0,0,0,.15)}
  .tab:hover:not(.active){background:#D4DCE8;color:var(--navy)}

  .sec-hdr{background:var(--navy);color:#fff;font-size:9.5px;font-weight:700;letter-spacing:.07em;text-transform:uppercase;padding:6px 12px;border-radius:6px 6px 0 0}
  .sec-hdr.blue{background:var(--blue)}
  .sec-hdr.green{background:#1B5E20}
  .sec-hdr.gold{background:#7A5B10}
  .sec-body{border:1px solid var(--border);border-top:none;border-radius:0 0 6px 6px;padding:4px 12px 8px;margin-bottom:12px;background:var(--card)}
  .row{display:flex;justify-content:space-between;align-items:flex-start;padding:6px 0;border-bottom:1px solid #EEF1F6;font-size:12.5px}
  .row:last-child{border:none}
  .rl{color:var(--gray)}
  .rl.ind{padding-left:12px;font-size:12px}
  .rv{font-weight:600;color:var(--navy);text-align:right}
  .rv.g{color:var(--green)}
  .rv.r{color:var(--red)}
  .rv.gold{color:#7A5B10}

  .mini2{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px}

  .cdi-info-box{background:#E8F5E9;border:1px solid #81C784;border-radius:8px;padding:12px 14px;margin-bottom:12px}
  .cdi-info-title{font-size:12px;font-weight:700;color:#1B5E20;margin-bottom:8px;display:flex;align-items:center;gap:6px}
  .cdi-info-row{display:flex;justify-content:space-between;font-size:11.5px;padding:4px 0;border-bottom:1px solid #C8E6C9}
  .cdi-info-row:last-child{border:none}
  .cdi-info-lbl{color:#2E7D32}
  .cdi-info-val{font-weight:600;color:#1B5E20}

  .irpf-note{background:#E3F2FD;border:1px solid #90CAF9;border-radius:8px;padding:10px 12px;font-size:11px;color:#0D47A1;line-height:1.6;margin-top:10px}
  .irpf-note strong{font-weight:700}

  .tax-types{background:#F8F9FA;border-radius:8px;padding:10px 12px;margin-top:4px}
  .tax-type-row{display:flex;justify-content:space-between;font-size:11.5px;padding:4px 0;border-bottom:1px solid var(--border)}
  .tax-type-row:last-child{border:none}

  .proj-table{width:100%;border-collapse:collapse;font-size:12px;margin-bottom:14px}
  .proj-table th{background:var(--navy);color:#fff;padding:7px 8px;font-weight:700;text-align:right;font-size:11px}
  .proj-table th:first-child{text-align:left;border-radius:4px 0 0 0}
  .proj-table th:last-child{border-radius:0 4px 0 0}
  .proj-table td{padding:6px 8px;border-bottom:1px solid #EEF1F6;text-align:right;color:var(--navy)}
  .proj-table td:first-child{text-align:left;color:var(--gray)}
  .proj-table tr:nth-child(even) td{background:#F8FAFC}
  .proj-table tr:last-child td{font-weight:700;color:var(--green)}

  .bar-section{margin-top:10px}
  .bar-label{font-size:11px;font-weight:700;color:var(--gray);margin-bottom:8px;text-transform:uppercase;letter-spacing:.04em}
  .bar-row{display:flex;align-items:center;gap:8px;margin-bottom:6px}
  .bar-yr{font-size:11px;color:var(--gray);width:32px;flex-shrink:0}
  .bar-bg{flex:1;height:14px;background:#EEF1F6;border-radius:3px;overflow:hidden}
  .bar-fill{height:100%;border-radius:3px;background:linear-gradient(90deg,var(--navy),var(--blue));transition:width .3s}
  .bar-pct{font-size:11px;font-weight:700;color:var(--navy);width:38px;text-align:right}

  .footer-note{background:#FFF5F5;border:1px solid #FFCDD2;border-radius:8px;padding:10px 14px;font-size:10.5px;color:#B71C1C;line-height:1.6;margin-top:16px}
  .footer-note strong{font-weight:700}

  .site-footer{text-align:center;margin-top:24px;font-size:11px;color:var(--gray)}
  .site-footer a{color:var(--blue);text-decoration:none;font-weight:600}

  @media(max-width:680px){
    .kpi-strip{grid-template-columns:repeat(2,1fr)}
    .kpi:last-child{grid-column:span 2}
    .main-grid{grid-template-columns:1fr}
    .site-title{font-size:18px}
  }
</style>
</head>
<body>
<div class="page-wrap">

  <div class="site-header">
    <div class="site-header-top">
      <div>
        <div class="brand">BLINDESA S.A. · Asesoría de Inversiones</div>
        <div class="site-title">Calculadora de Inversión Inmobiliaria</div>
        <div class="site-sub">Paraguay 2026 · Proyecciones con impuestos reales</div>
      </div>
      <div class="cdi-badge"><i class="ti ti-circle-check" style="font-size:14px"></i> CDI España–Paraguay vigente desde 14/10/2024</div>
    </div>
    <div class="gold-bar"></div>
  </div>

  <div class="kpi-strip">
    <div class="kpi"><div class="kpi-label">Inversión</div><div class="kpi-val" id="k-inv">—</div></div>
    <div class="kpi"><div class="kpi-label">Renta neta/año</div><div class="kpi-val" id="k-net">—</div><div class="kpi-sub" id="k-mes">—</div></div>
    <div class="kpi gold"><div class="kpi-label">Rentab. neta</div><div class="kpi-val" id="k-yield">—</div><div class="kpi-sub">anual en USD</div></div>
    <div class="kpi teal"><div class="kpi-label">Ahorro CDI/año</div><div class="kpi-val" id="k-cdi">—</div><div class="kpi-sub">deducible IRPF</div></div>
    <div class="kpi gold"><div class="kpi-label">Retorno 5 años</div><div class="kpi-val" id="k-5y">—</div><div class="kpi-sub">renta + plusvalía</div></div>
  </div>

  <div class="main-grid">
    <div>
      <div class="panel">
        <div class="panel-title"><i class="ti ti-building" style="font-size:15px"></i> Parámetros de inversión</div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Precio de compra</span><span class="sl-val" id="lv-inv">$80,000</span></div>
          <input type="range" min="40000" max="300000" step="1000" value="80000" id="s-inv">
          <div class="sl-hint">Dpto. residencial Asunción</div>
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Alquiler mensual</span><span class="sl-val" id="lv-rent">$850</span></div>
          <input type="range" min="300" max="3000" step="10" value="850" id="s-rent">
          <div class="sl-hint">Mercado 2026: $6–13/m²/mes</div>
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Ocupación</span><span class="sl-val" id="lv-occ">92%</span></div>
          <input type="range" min="70" max="100" step="1" value="92" id="s-occ">
          <div class="sl-hint">Vacancia media Asunción ~8%</div>
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Apreciación anual</span><span class="sl-val" id="lv-app">6.0%</span></div>
          <input type="range" min="2" max="12" step="0.5" value="6" id="s-app">
          <div class="sl-hint">Histórico Asunción: 5–8%/año</div>
        </div>
      </div>

      <div class="panel">
        <div class="panel-title"><i class="ti ti-receipt-tax" style="font-size:15px"></i> Gastos e impuestos</div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Contabilidad/admin</span><span class="sl-val" id="lv-adm">$150/mes</span></div>
          <input type="range" min="50" max="500" step="10" value="150" id="s-adm">
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Imp. inmobiliario/año</span><span class="sl-val" id="lv-ptax">$200</span></div>
          <input type="range" min="100" max="1000" step="10" value="200" id="s-ptax">
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Mantenimiento</span><span class="sl-val" id="lv-maint">0.4%</span></div>
          <input type="range" min="0.2" max="2" step="0.1" value="0.4" id="s-maint">
          <div class="sl-hint">% del valor de compra/año</div>
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Servicios básicos</span><span class="sl-val" id="lv-util">$30/mes</span></div>
          <input type="range" min="20" max="200" step="5" value="30" id="s-util">
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">IVA alquiler Paraguay</span><span class="sl-val" id="lv-iva">5%</span></div>
          <input type="range" min="5" max="10" step="5" value="5" id="s-iva">
          <div class="sl-hint">5% vivienda · 10% comercial</div>
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">INR renta Paraguay</span><span class="sl-val" id="lv-itr">10%</span></div>
          <input type="range" min="5" max="15" step="0.5" value="10" id="s-itr">
          <div class="sl-hint">Triple 10 · deducible CDI</div>
        </div>
        <div class="sl-row">
          <div class="sl-head"><span class="sl-label">Tramo IRPF España</span><span class="sl-val" id="lv-irpf">24%</span></div>
          <input type="range" min="19" max="47" step="1" value="24" id="s-irpf">
          <div class="sl-hint">Tipo marginal del inversor</div>
        </div>
      </div>
    </div>

    <div>
      <div class="tabs">
        <button class="tab active" onclick="setTab('flujo',this)">Flujo de caja</button>
        <button class="tab" onclick="setTab('cdi',this)">CDI · Ahorro fiscal</button>
        <button class="tab" onclick="setTab('impuestos',this)">Impuestos PY</button>
        <button class="tab" onclick="setTab('proyeccion',this)">Proyección 5 años</button>
      </div>

      <div id="tab-flujo">
        <div class="sec-hdr">A. Ingresos anuales</div>
        <div class="sec-body">
          <div class="row"><span class="rl">Alquiler bruto (12 meses)</span><span class="rv" id="r-gross">—</span></div>
          <div class="row"><span class="rl ind">(-) Vacancia</span><span class="rv r" id="r-vac">—</span></div>
          <div class="row"><span class="rl">Alquiler efectivo anual</span><span class="rv" id="r-eff">—</span></div>
          <div class="row"><span class="rl ind">(-) IVA repercutido Paraguay</span><span class="rv r" id="r-iva">—</span></div>
          <div class="row"><span class="rl">Ingreso neto de IVA</span><span class="rv" id="r-netiva">—</span></div>
        </div>
        <div class="sec-hdr blue">B. Gastos operativos anuales</div>
        <div class="sec-body">
          <div class="row"><span class="rl">Contabilidad / administración</span><span class="rv r" id="r-adm">—</span></div>
          <div class="row"><span class="rl">Impuesto inmobiliario</span><span class="rv r" id="r-ptax">—</span></div>
          <div class="row"><span class="rl">Mantenimiento y reparaciones</span><span class="rv r" id="r-maint">—</span></div>
          <div class="row"><span class="rl">Servicios básicos (vacancia)</span><span class="rv r" id="r-util">—</span></div>
          <div class="row"><span class="rl">Total gastos operativos</span><span class="rv" id="r-totexp">—</span></div>
        </div>
        <div class="sec-hdr">C. Resultado neto Paraguay</div>
        <div class="sec-body">
          <div class="row"><span class="rl">Resultado antes de imp. renta (EBT)</span><span class="rv" id="r-ebt">—</span></div>
          <div class="row"><span class="rl ind">(-) INR Paraguay (10%)</span><span class="rv r" id="r-itr">—</span></div>
          <div class="row"><span class="rl">Renta neta anual</span><span class="rv g" id="r-net">—</span></div>
          <div class="row"><span class="rl">Renta neta mensual</span><span class="rv" id="r-netm">—</span></div>
        </div>
        <div class="mini2">
          <div class="kpi"><div class="kpi-label">Rentabilidad bruta</div><div class="kpi-val" id="r-gyield">—</div></div>
          <div class="kpi gold"><div class="kpi-label">Rentabilidad neta</div><div class="kpi-val" id="r-nyield">—</div></div>
        </div>
      </div>

      <div id="tab-cdi" style="display:none">
        <div class="cdi-info-box">
          <div class="cdi-info-title"><i class="ti ti-circle-check" style="font-size:15px"></i> CDI España–Paraguay · en vigor desde 14/10/2024</div>
          <div class="cdi-info-row"><span class="cdi-info-lbl">Firmado</span><span class="cdi-info-val">25 marzo 2023 · Santo Domingo</span></div>
          <div class="cdi-info-row"><span class="cdi-info-lbl">Ratif. Paraguay</span><span class="cdi-info-val">Ley N° 7.271 · 29 mayo 2024</span></div>
          <div class="cdi-info-row"><span class="cdi-info-lbl">Ratif. España</span><span class="cdi-info-val">BOE · 29 julio 2024</span></div>
          <div class="cdi-info-row"><span class="cdi-info-lbl">Vigor pleno</span><span class="cdi-info-val">1 enero 2025</span></div>
          <div class="cdi-info-row"><span class="cdi-info-lbl">Impuestos cubiertos</span><span class="cdi-info-val">INR · IRP · IRE · IDU / IRPF · IS · IRNR</span></div>
        </div>
        <div class="sec-hdr green">Ahorro fiscal CDI para el inversor español</div>
        <div class="sec-body">
          <div class="row"><span class="rl">INR pagado en Paraguay</span><span class="rv r" id="c-inr">—</span></div>
          <div class="row"><span class="rl">IVA pagado en Paraguay</span><span class="rv r" id="c-iva">—</span></div>
          <div class="row"><span class="rl">Total impuestos PY deducibles</span><span class="rv" id="c-totpy">—</span></div>
          <div class="row"><span class="rl">Tipo marginal IRPF España</span><span class="rv" id="c-irpf-rate">—</span></div>
          <div class="row"><span class="rl">IRPF bruto sin CDI</span><span class="rv r" id="c-irpf-bruto">—</span></div>
          <div class="row"><span class="rl ind">(-) Deducción doble imposición</span><span class="rv g" id="c-deduccion">—</span></div>
          <div class="row"><span class="rl">IRPF neto a pagar en España</span><span class="rv r" id="c-irpf-neto">—</span></div>
          <div class="row"><span class="rl">Ahorro fiscal CDI / año</span><span class="rv g" id="c-ahorro">—</span></div>
        </div>
        <div class="sec-hdr gold">Carga fiscal total consolidada (PY + ES)</div>
        <div class="sec-body">
          <div class="row"><span class="rl">Impuestos pagados en Paraguay</span><span class="rv r" id="c-py-total">—</span></div>
          <div class="row"><span class="rl">IRPF neto en España</span><span class="rv r" id="c-es-total">—</span></div>
          <div class="row"><span class="rl">Carga fiscal total</span><span class="rv" id="c-total-tax">—</span></div>
          <div class="row"><span class="rl">% sobre renta bruta</span><span class="rv" id="c-total-pct">—</span></div>
          <div class="row"><span class="rl">Renta neta final (PY + ES)</span><span class="rv g" id="c-net-final">—</span></div>
        </div>
        <div class="irpf-note">
          <strong>¿Cómo funciona el CDI?</strong> Los impuestos pagados en Paraguay (INR 10%) se deducen del IRPF español que correspondería por esas mismas rentas. No tributás dos veces: lo que pagás en Paraguay lo descontás en España hasta el límite del impuesto español aplicable. Consulte con BLINDESA S.A. para optimizar su estructura al amparo del CDI.
        </div>
      </div>

      <div id="tab-impuestos" style="display:none">
        <div class="sec-hdr">Resumen fiscal anual en Paraguay</div>
        <div class="sec-body">
          <div class="row"><span class="rl">IVA sobre alquiler</span><span class="rv r" id="t-iva">—</span></div>
          <div class="row"><span class="rl">Impuesto inmobiliario</span><span class="rv r" id="t-ptax">—</span></div>
          <div class="row"><span class="rl">INR impuesto a la renta (10%)</span><span class="rv r" id="t-itr">—</span></div>
          <div class="row"><span class="rl">Total impuestos Paraguay / año</span><span class="rv" id="t-tot">—</span></div>
          <div class="row"><span class="rl">% sobre ingreso bruto</span><span class="rv" id="t-pct">—</span></div>
        </div>
        <div class="sec-hdr blue">Impuesto en venta (no residente · año 5)</div>
        <div class="sec-body">
          <div class="row"><span class="rl">Plusvalía bruta estimada</span><span class="rv" id="t-cg">—</span></div>
          <div class="row"><span class="rl">INR venta (30% presunto × 15% = 4.5%)</span><span class="rv r" id="t-cgt">—</span></div>
          <div class="row"><span class="rl">Plusvalía neta</span><span class="rv g" id="t-ncg">—</span></div>
        </div>
        <div class="tax-types">
          <div style="font-size:12px;font-weight:700;color:var(--navy);margin-bottom:8px">Sistema «Triple 10» · Paraguay 2026</div>
          <div class="tax-type-row"><span style="font-size:12px;color:var(--gray)">IVA alquiler vivienda</span><span style="font-size:12px;font-weight:700;color:var(--navy)">5%</span></div>
          <div class="tax-type-row"><span style="font-size:12px;color:var(--gray)">IVA alquiler comercial/oficinas</span><span style="font-size:12px;font-weight:700;color:var(--navy)">10%</span></div>
          <div class="tax-type-row"><span style="font-size:12px;color:var(--gray)">INR renta alquiler (no residente)</span><span style="font-size:12px;font-weight:700;color:var(--navy)">10% <span style="font-size:10px;color:var(--gray);font-weight:400">(deducible CDI)</span></span></div>
          <div class="tax-type-row"><span style="font-size:12px;color:var(--gray)">INR ganancia capital en venta</span><span style="font-size:12px;font-weight:700;color:var(--navy)">4.5% ef.</span></div>
          <div class="tax-type-row"><span style="font-size:12px;color:var(--gray)">Impuesto inmobiliario municipal</span><span style="font-size:12px;font-weight:700;color:var(--navy)">~1% s/ valor fiscal</span></div>
          <div class="tax-type-row"><span style="font-size:12px;color:var(--gray)">Impuesto patrimonial</span><span style="font-size:12px;font-weight:700;color:#1B5E20">No existe</span></div>
        </div>
      </div>

      <div id="tab-proyeccion" style="display:none">
        <table class="proj-table">
          <thead><tr>
            <th>Año</th><th>Valor prop.</th><th>Renta acum.</th><th>Total acum.</th><th>Rentab.</th>
          </tr></thead>
          <tbody id="proj-body"></tbody>
        </table>
        <div class="bar-section">
          <div class="bar-label">Rentabilidad acumulada por año</div>
          <div id="bars"></div>
        </div>
        <div class="mini2" style="margin-top:14px">
          <div class="kpi"><div class="kpi-label">Renta neta 5 años</div><div class="kpi-val" id="p-rent5">—</div></div>
          <div class="kpi"><div class="kpi-label">Plusvalía neta 5 años</div><div class="kpi-val" id="p-cap5">—</div></div>
          <div class="kpi"><div class="kpi-label">Total retorno 5 años</div><div class="kpi-val" id="p-tot5">—</div></div>
          <div class="kpi gold"><div class="kpi-label">Rentab. acumulada</div><div class="kpi-val" id="p-pct5">—</div></div>
        </div>
      </div>
    </div>
  </div>

  <div class="footer-note">
    <strong>Aviso legal:</strong> Documento informativo. Los cálculos son proyecciones estimadas basadas en datos de mercado de Asunción 2026 y normativa fiscal vigente. El cálculo CDI es orientativo; la deducción efectiva depende de la situación fiscal particular de cada inversor. Consulte con <strong>BLINDESA S.A.</strong> para asesoramiento personalizado antes de realizar cualquier decisión de inversión.
  </div>

  <div class="site-footer">
    &copy; 2026 BLINDESA S.A. · Asunción, Paraguay &nbsp;|&nbsp; Calculadora de inversión inmobiliaria
  </div>

</div>

<script>
function usd(v){return'$'+Math.round(v).toLocaleString('es-ES')}
function pp(v,d){return(typeof d==='undefined'?v.toFixed(1):v.toFixed(d))+'%'}
function set(id,v){var e=document.getElementById(id);if(e)e.textContent=v}

function getP(){
  return{
    inv:  +document.getElementById('s-inv').value,
    rent: +document.getElementById('s-rent').value,
    occ:  +document.getElementById('s-occ').value/100,
    app:  +document.getElementById('s-app').value/100,
    adm:  +document.getElementById('s-adm').value,
    ptax: +document.getElementById('s-ptax').value,
    maint:+document.getElementById('s-maint').value/100,
    util: +document.getElementById('s-util').value,
    iva:  +document.getElementById('s-iva').value/100,
    itr:  +document.getElementById('s-itr').value/100,
    irpf: +document.getElementById('s-irpf').value/100,
  }
}

function calc(p){
  var gross  =p.rent*12;
  var eff    =gross*p.occ;
  var ivaP   =eff*p.iva;
  var netIva =eff-ivaP;
  var admA   =p.adm*12;
  var maint  =p.inv*p.maint;
  var utilA  =p.util*12;
  var totExp =admA+maint+utilA+p.ptax;
  var ebt    =netIva-totExp;
  var itrP   =Math.max(0,ebt*p.itr);
  var net    =ebt-itrP;
  var gY     =gross/p.inv*100;
  var nY     =net/p.inv*100;
  var totTaxPY=ivaP+p.ptax+itrP;
  var irpfBruto=Math.max(0,net*p.irpf);
  var deduccion=Math.min(itrP,irpfBruto);
  var irpfNeto=Math.max(0,irpfBruto-deduccion);
  var ahorro  =irpfBruto-irpfNeto;
  var netFinal=net-irpfNeto;
  var v5     =p.inv*Math.pow(1+p.app,5);
  var cg     =v5-p.inv;
  var cgt    =cg*0.045;
  var ncg    =cg-cgt;
  var tot5   =(net*5+ncg)/p.inv*100;
  var years  =[];
  for(var i=1;i<=5;i++){
    var v=p.inv*Math.pow(1+p.app,i);
    var cr=net*i;
    var cgi=(v-p.inv)*(1-0.045);
    var tot=cr+cgi;
    years.push({yr:i,v:v,cr:cr,tot:tot,pct:tot/p.inv*100});
  }
  return{gross,eff,ivaP,netIva,admA,maint,utilA,totExp,ebt,itrP,net,gY,nY,
         totTaxPY,irpfBruto,deduccion,irpfNeto,ahorro,netFinal,v5,cg,cgt,ncg,tot5,years};
}

function update(){
  var p=getP(); var r=calc(p);
  set('lv-inv','$'+p.inv.toLocaleString('es-ES'));
  set('lv-rent','$'+p.rent);
  set('lv-occ',Math.round(p.occ*100)+'%');
  set('lv-app',pp(p.app*100));
  set('lv-adm','$'+p.adm+'/mes');
  set('lv-ptax','$'+p.ptax);
  set('lv-maint',pp(p.maint*100));
  set('lv-util','$'+p.util+'/mes');
  set('lv-iva',Math.round(p.iva*100)+'%');
  set('lv-itr',pp(p.itr*100));
  set('lv-irpf',Math.round(p.irpf*100)+'%');
  set('k-inv','$'+p.inv.toLocaleString('es-ES'));
  set('k-net',usd(r.net)); set('k-mes',usd(r.net/12)+'/mes');
  set('k-yield',pp(r.nY)); set('k-cdi',usd(r.ahorro)); set('k-5y',pp(r.tot5));
  set('r-gross',usd(r.gross)); set('r-vac','- '+usd(r.gross-r.eff));
  set('r-eff',usd(r.eff)); set('r-iva','- '+usd(r.ivaP));
  set('r-netiva',usd(r.netIva)); set('r-adm','- '+usd(r.admA));
  set('r-ptax','- '+usd(p.ptax)); set('r-maint','- '+usd(r.maint));
  set('r-util','- '+usd(r.utilA)); set('r-totexp',usd(r.totExp));
  set('r-ebt',usd(r.ebt)); set('r-itr','- '+usd(r.itrP));
  set('r-net',usd(r.net)); set('r-netm',usd(r.net/12));
  set('r-gyield',pp(r.gY)); set('r-nyield',pp(r.nY));
  set('c-inr','- '+usd(r.itrP)); set('c-iva','- '+usd(r.ivaP));
  set('c-totpy',usd(r.totTaxPY)); set('c-irpf-rate',Math.round(p.irpf*100)+'%');
  set('c-irpf-bruto','- '+usd(r.irpfBruto)); set('c-deduccion','+ '+usd(r.deduccion));
  set('c-irpf-neto','- '+usd(r.irpfNeto)); set('c-ahorro',usd(r.ahorro));
  set('c-py-total','- '+usd(r.totTaxPY)); set('c-es-total','- '+usd(r.irpfNeto));
  set('c-total-tax',usd(r.totTaxPY+r.irpfNeto));
  set('c-total-pct',pp((r.totTaxPY+r.irpfNeto)/r.gross*100));
  set('c-net-final',usd(r.netFinal));
  set('t-iva',usd(r.ivaP)); set('t-ptax',usd(p.ptax)); set('t-itr',usd(r.itrP));
  set('t-tot',usd(r.totTaxPY)); set('t-pct',pp(r.totTaxPY/r.gross*100));
  set('t-cg',usd(r.cg)); set('t-cgt','- '+usd(r.cgt)); set('t-ncg',usd(r.ncg));
  var pb=document.getElementById('proj-body'); pb.innerHTML='';
  r.years.forEach(function(y){
    var tr=document.createElement('tr');
    tr.innerHTML='<td>Año '+y.yr+'</td><td>'+usd(y.v)+'</td><td>'+usd(y.cr)+'</td><td>'+usd(y.tot)+'</td><td>'+pp(y.pct)+'</td>';
    pb.appendChild(tr);
  });
  var bars=document.getElementById('bars'); bars.innerHTML='';
  var mx=Math.max.apply(null,r.years.map(function(y){return y.pct}));
  r.years.forEach(function(y){
    var d=document.createElement('div'); d.className='bar-row';
    d.innerHTML='<span class="bar-yr">Año '+y.yr+'</span><div class="bar-bg"><div class="bar-fill" style="width:'+Math.round(y.pct/mx*100)+'%"></div></div><span class="bar-pct">'+pp(y.pct)+'</span>';
    bars.appendChild(d);
  });
  set('p-rent5',usd(r.net*5)); set('p-cap5',usd(r.ncg));
  set('p-tot5',usd(r.net*5+r.ncg)); set('p-pct5',pp(r.tot5));
}

function setTab(name,btn){
  ['flujo','cdi','impuestos','proyeccion'].forEach(function(t){
    document.getElementById('tab-'+t).style.display=t===name?'block':'none';
  });
  document.querySelectorAll('.tab').forEach(function(b){b.classList.remove('active')});
  btn.classList.add('active');
}

['s-inv','s-rent','s-occ','s-app','s-adm','s-ptax','s-maint','s-util','s-iva','s-itr','s-irpf'].forEach(function(id){
  document.getElementById(id).addEventListener('input',update);
});
update();
</script>
</body>
</html>
