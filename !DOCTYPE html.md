<!DOCTYPE html>  
<html lang="th">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Health Tracker Dashboard — 7–13 ก.ย.</title>  
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>  
  <style>  
    :root {  
      --bg: #f4f7f9;  
      --surface: #ffffff;  
      --surface-subtle: #f9fbfc;  
      --text-main: #182230;  
      --text-muted: #5b6b7c;  
      --border: #e3e9ef;  
      --primary: #0ea5e9;  
      --primary-soft: #e0f2fe;  
      --teal: #0d9488;  
      --teal-soft: #ccfbf1;  
      --indigo: #4f46e5;  
      --indigo-soft: #e0e7ff;  
      --amber: #d97706;  
      --amber-soft: #fef3c7;  
      --radius: 14px;  
      --shadow: 0 4px 18px rgba(24, 34, 48, 0.05);  
    }  
  
    * {  
      box-sizing: border-box;  
      margin: 0;  
      padding: 0;  
    }  
  
    body {  
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Noto Sans Thai", sans-serif;  
      background-color: var(--bg);  
      color: var(--text-main);  
      line-height: 1.55;  
      padding: 28px 18px 48px;  
    }  
  
    .container {  
      max-width: 1080px;  
      margin: 0 auto;  
    }  
  
    header {  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: space-between;  
      align-items: flex-end;  
      gap: 12px;  
      margin-bottom: 24px;  
    }  
  
    .header-title h1 {  
      font-size: 1.65rem;  
      font-weight: 700;  
      letter-spacing: -0.02em;  
      color: var(--text-main);  
    }  
  
    .header-title p {  
      color: var(--text-muted);  
      font-size: 0.95rem;  
      margin-top: 4px;  
    }  
  
    .meta-pills {  
      display: flex;  
      flex-wrap: wrap;  
      gap: 8px;  
    }  
  
    .pill {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      padding: 6px 12px;  
      border-radius: 999px;  
      font-size: 0.85rem;  
      color: var(--text-muted);  
      box-shadow: var(--shadow);  
    }  
  
    .pill strong {  
      color: var(--text-main);  
    }  
  
    /* KPI Grid */  
    .kpi-grid {  
      display: grid;  
      grid-template-columns: repeat(4, 1fr);  
      gap: 16px;  
      margin-bottom: 22px;  
    }  
  
    .kpi-card {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: var(--radius);  
      padding: 18px 20px;  
      box-shadow: var(--shadow);  
      display: flex;  
      flex-direction: column;  
      justify-content: space-between;  
      gap: 8px;  
    }  
  
    .kpi-label {  
      font-size: 0.85rem;  
      font-weight: 600;  
      color: var(--text-muted);  
    }  
  
    .kpi-value {  
      font-size: 1.7rem;  
      font-weight: 700;  
      letter-spacing: -0.02em;  
    }  
  
    .kpi-sub {  
      font-size: 0.8rem;  
      color: var(--text-muted);  
    }  
  
    .badge {  
      display: inline-block;  
      padding: 2px 8px;  
      border-radius: 999px;  
      font-size: 0.75rem;  
      font-weight: 600;  
      margin-right: 4px;  
    }  
  
    .badge-teal { background: var(--teal-soft); color: var(--teal); }  
    .badge-indigo { background: var(--indigo-soft); color: var(--indigo); }  
    .badge-sky { background: var(--primary-soft); color: #0284c7; }  
    .badge-amber { background: var(--amber-soft); color: var(--amber); }  
  
    /* Chart Section */  
    .card {  
      background: var(--surface);  
      border: 1px solid var(--border);  
      border-radius: var(--radius);  
      padding: 22px;  
      box-shadow: var(--shadow);  
      margin-bottom: 22px;  
    }  
  
    .card-header {  
      display: flex;  
      flex-wrap: wrap;  
      justify-content: space-between;  
      align-items: center;  
      gap: 10px;  
      margin-bottom: 16px;  
    }  
  
    .card-header h2 {  
      font-size: 1.1rem;  
      font-weight: 700;  
    }  
  
    .card-header span {  
      font-size: 0.84rem;  
      color: var(--text-muted);  
    }  
  
    .chart-wrap {  
      position: relative;  
      height: 310px;  
      width: 100%;  
    }  
  
    /* Table Section */  
    .table-wrap {  
      overflow-x: auto;  
    }  
  
    table {  
      width: 100%;  
      border-collapse: collapse;  
      text-align: left;  
      font-size: 0.92rem;  
    }  
  
    th {  
      background: var(--surface-subtle);  
      color: var(--text-muted);  
      font-weight: 600;  
      font-size: 0.82rem;  
      text-transform: none;  
      padding: 12px 14px;  
      border-bottom: 1px solid var(--border);  
      white-space: nowrap;  
    }  
  
    td {  
      padding: 13px 14px;  
      border-bottom: 1px solid var(--border);  
      vertical-align: middle;  
    }  
  
    tbody tr:last-child td {  
      border-bottom: none;  
    }  
  
    tbody tr:hover {  
      background: var(--surface-subtle);  
    }  
  
    .day-cell {  
      font-weight: 600;  
      white-space: nowrap;  
    }  
  
    .duration-pill {  
      background: var(--teal-soft);  
      color: var(--teal);  
      font-weight: 600;  
      font-size: 0.82rem;  
      padding: 3px 9px;  
      border-radius: 999px;  
      white-space: nowrap;  
    }  
  
    .status-ok {  
      color: var(--teal);  
      font-weight: 600;  
      font-size: 0.82rem;  
    }  
  
    .status-warn {  
      color: var(--amber);  
      font-weight: 600;  
      font-size: 0.82rem;  
    }  
  
    .footnote {  
      font-size: 0.82rem;  
      color: var(--text-muted);  
      margin-top: 12px;  
    }  
  
    @media (max-width: 900px) {  
      .kpi-grid {  
        grid-template-columns: repeat(2, 1fr);  
      }  
    }  
  
    @media (max-width: 540px) {  
      .kpi-grid {  
        grid-template-columns: 1fr;  
      }  
      .chart-wrap {  
        height: 260px;  
      }  
    }  
  </style>  
</head>  
<body>  
  <div class="container">  
    <header>  
      <div class="header-title">  
        <h1>แดชบอร์ดสุขภาพส่วนตัว (7 วัน)</h1>  
        <p>สรุปการออกกำลังกาย การนอนหลับ และการดื่มน้ำรายวัน</p>  
      </div>  
      <div class="meta-pills">  
        <div class="pill">ช่วงเวลา: <strong>7–13 ก.ย.</strong></div>  
        <div class="pill">น้ำหนักตัว: <strong>65 กก.</strong></div>  
        <div class="pill">เป้าหมายออกกำลังกาย: <strong>5 วัน/สัปดาห์</strong></div>  
      </div>  
    </header>  
  
    <!-- 4 KPI Cards -->  
    <section class="kpi-grid" aria-label="สรุปตัวชี้วัดสำคัญ">  
      <div class="kpi-card">  
        <div class="kpi-label">จำนวนวันออกกำลังกาย</div>  
        <div class="kpi-value" style="color: var(--teal);" id="kpiDays">7 วัน</div>  
        <div class="kpi-sub"><span class="badge badge-teal">เกินเป้า +2 วัน</span> เป้าหมาย 5 วัน/สัปดาห์</div>  
      </div>  
  
      <div class="kpi-card">  
        <div class="kpi-label">เวลารวมออกกำลังกาย</div>  
        <div class="kpi-value" style="color: var(--teal);" id="kpiTotalTime">220 นาที</div>  
        <div class="kpi-sub" id="kpiAvgTime">3 ชม. 40 นาที • เฉลี่ย 31.4 นาที/วัน</div>  
      </div>  
  
      <div class="kpi-card">  
        <div class="kpi-label">ชั่วโมงนอนเฉลี่ย</div>  
        <div class="kpi-value" style="color: var(--indigo);" id="kpiAvgSleep">7.1 ชม.</div>  
        <div class="kpi-sub"><span class="badge badge-indigo">อยู่ในเกณฑ์</span> มาตรฐานผู้ใหญ่ 7–9 ชม./คืน</div>  
      </div>  
  
      <div class="kpi-card">  
        <div class="kpi-label">ปริมาณน้ำเฉลี่ย</div>  
        <div class="kpi-value" style="color: #0284c7;" id="kpiAvgWater">1.69 ลิตร</div>  
        <div class="kpi-sub"><span class="badge badge-amber">ต่ำกว่าเกณฑ์เล็กน้อย</span> อ้างอิง ~2.0–2.3 ลิตร/วัน</div>  
      </div>  
    </section>  
  
    <!-- Trend Chart -->  
    <section class="card" aria-label="กราฟแนวโน้มชั่วโมงนอนและปริมาณน้ำ">  
      <div class="card-header">  
        <h2>แนวโน้มชั่วโมงนอนและปริมาณน้ำ (7 วัน)</h2>  
        <span>แกนซ้าย: ชั่วโมงนอน (ชม.) • แกนขวา: ปริมาณน้ำ (ลิตร)</span>  
      </div>  
      <div class="chart-wrap">  
        <canvas id="healthTrendChart"></canvas>  
      </div>  
    </section>  
  
    <!-- Daily Activity Log -->  
    <section class="card" aria-label="รายการกิจกรรมแต่ละวัน">  
      <div class="card-header">  
        <h2>รายการกิจกรรมและการดูแลสุขภาพรายวัน</h2>  
        <span>เรียงลำดับจากวันจันทร์ถึงวันอาทิตย์</span>  
      </div>  
      <div class="table-wrap">  
        <table>  
          <thead>  
            <tr>  
              <th>วันที่</th>  
              <th>กิจกรรม</th>  
              <th>ระยะเวลา</th>  
              <th>การนอน</th>  
              <th>ปริมาณน้ำ</th>  
            </tr>  
          </thead>  
          <tbody id="activityTableBody"></tbody>  
        </table>  
      </div>  
      <p class="footnote">  
        * เกณฑ์อ้างอิงเบื้องต้น: การนอนผู้ใหญ่ 7–9 ชม./คืน และปริมาณน้ำพื้นฐาน ~30–35 มล. × น้ำหนักตัว (65 กก. ≈ 1.95–2.28 ลิตร/วัน ยังไม่รวมน้ำชดเชยเหงื่อจากการออกกำลังกาย)  
      </p>  
    </section>  
  </div>  
  
  <script>  
    const logs = [  
      { date: "7 ก.ย.", day: "จันทร์", activity: "วิ่ง", minutes: 30, sleep: 7.2, water: 1.8 },  
      { date: "8 ก.ย.", day: "อังคาร", activity: "ปั่นจักรยาน", minutes: 45, sleep: 6.5, water: 1.5 },  
      { date: "9 ก.ย.", day: "พุธ", activity: "เดินเร็ว", minutes: 25, sleep: 7.0, water: 1.7 },  
      { date: "10 ก.ย.", day: "พฤหัสบดี", activity: "วิ่ง", minutes: 20, sleep: 6.8, water: 1.6 },  
      { date: "11 ก.ย.", day: "ศุกร์", activity: "ปั่นจักรยาน", minutes: 35, sleep: 7.5, water: 1.9 },  
      { date: "12 ก.ย.", day: "เสาร์", activity: "เดินออกกำลังกาย", minutes: 40, sleep: 7.1, water: 1.8 },  
      { date: "13 ก.ย.", day: "อาทิตย์", activity: "วิ่งเบา ๆ", minutes: 25, sleep: 6.9, water: 1.6 }  
    ];  
  
    // Populate KPIs dynamically  
    const workoutDays = logs.filter(item => item.minutes > 0).length;  
    const totalMinutes = logs.reduce((sum, item) => sum + item.minutes, 0);  
    const avgMinutes = (totalMinutes / logs.length).toFixed(1);  
    const hoursPart = Math.floor(totalMinutes / 60);  
    const minsPart = totalMinutes % 60;  
  
    const avgSleep = (logs.reduce((sum, item) => sum + item.sleep, 0) / logs.length).toFixed(1);  
    const avgWater = (logs.reduce((sum, item) => sum + item.water, 0) / logs.length).toFixed(2);  
  
    document.getElementById("kpiDays").textContent = `${workoutDays} วัน`;  
    document.getElementById("kpiTotalTime").textContent = `${totalMinutes} นาที`;  
    document.getElementById("kpiAvgTime").textContent = `${hoursPart} ชม. ${minsPart} นาที • เฉลี่ย ${avgMinutes} นาที/วัน`;  
    document.getElementById("kpiAvgSleep").textContent = `${avgSleep} ชม.`;  
    document.getElementById("kpiAvgWater").textContent = `${avgWater} ลิตร`;  
  
    // Populate Table  
    const tbody = document.getElementById("activityTableBody");  
    logs.forEach(item => {  
      const tr = document.createElement("tr");  
      const sleepClass = item.sleep >= 7.0 ? "status-ok" : "status-warn";  
      const sleepNote = item.sleep >= 7.0 ? "ครบเกณฑ์" : "ต่ำกว่า 7 ชม.";  
      const waterClass = item.water >= 1.95 ? "status-ok" : "status-warn";  
      const waterNote = item.water >= 1.95 ? "ถึงเกณฑ์" : "เพิ่มอีกเล็กน้อย";  
  
      tr.innerHTML = `  
        <td class="day-cell">${item.date} (${item.day})</td>  
        <td>${item.activity}</td>  
        <td><span class="duration-pill">${item.minutes} นาที</span></td>  
        <td>  
          <strong>${item.sleep.toFixed(1)} ชม.</strong>  
          <span class="${sleepClass}">(${sleepNote})</span>  
        </td>  
        <td>  
          <strong>${item.water.toFixed(1)} ลิตร</strong>  
          <span class="${waterClass}">(${waterNote})</span>  
        </td>  
      `;  
      tbody.appendChild(tr);  
    });  
  
    // Render Chart  
    const ctx = document.getElementById("healthTrendChart").getContext("2d");  
    new Chart(ctx, {  
      type: "line",  
      data: {  
        labels: logs.map(item => `${item.date} (${item.day.slice(0, 3)})`),  
        datasets: [  
          {  
            label: "ชั่วโมงนอน (ชม.)",  
            data: logs.map(item => item.sleep),  
            yAxisID: "ySleep",  
            borderColor: "#4f46e5",  
            backgroundColor: "rgba(79, 70, 229, 0.12)",  
            borderWidth: 2.5,  
            pointRadius: 5,  
            pointHoverRadius: 7,  
            pointBackgroundColor: "#4f46e5",  
            tension: 0.3,  
            fill: true  
          },  
          {  
            label: "ปริมาณน้ำ (ลิตร)",  
            data: logs.map(item => item.water),  
            yAxisID: "yWater",  
            borderColor: "#0284c7",  
            backgroundColor: "rgba(2, 132, 199, 0.10)",  
            borderWidth: 2.5,  
            borderDash: [5, 4],  
            pointRadius: 5,  
            pointHoverRadius: 7,  
            pointBackgroundColor: "#0284c7",  
            tension: 0.3,  
            fill: false  
          }  
        ]  
      },  
      options: {  
        responsive: true,  
        maintainAspectRatio: false,  
        interaction: {  
          mode: "index",  
          intersect: false  
        },  
        plugins: {  
          legend: {  
            position: "top",  
            labels: {  
              usePointStyle: true,  
              padding: 18,  
              font: {  
                family: "-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Noto Sans Thai', sans-serif",  
                size: 12.5  
              }  
            }  
          },  
          tooltip: {  
            padding: 10,  
            callbacks: {  
              label: function (context) {  
                const unit = context.dataset.yAxisID === "ySleep" ? " ชม." : " ลิตร";  
                return ` ${context.dataset.label}: ${context.parsed.y}${unit}`;  
              }  
            }  
          }  
        },  
        scales: {  
          ySleep: {  
            type: "linear",  
            position: "left",  
            min: 5.5,  
            max: 8.5,  
            title: {  
              display: true,  
              text: "ชั่วโมงนอน (ชม.)",  
              color: "#4f46e5",  
              font: { weight: "600" }  
            },  
            grid: {  
              color: "rgba(148, 163, 184, 0.2)"  
            }  
          },  
          yWater: {  
            type: "linear",  
            position: "right",  
            min: 1.0,  
            max: 2.5,  
            title: {  
              display: true,  
              text: "ปริมาณน้ำ (ลิตร)",  
              color: "#0284c7",  
              font: { weight: "600" }  
            },  
            grid: {  
              drawOnChartArea: false  
            }  
          },  
          x: {  
            grid: {  
              display: false  
            }  
          }  
        }  
      }  
    });  
  </script>  
</body>  
</html>  
