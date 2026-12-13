# crypto-analyzer
سایت تحلیل ارز

<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Crypto Analyzer</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<style>
*{box-sizing:border-box}
body{
  margin:0;
  background:#080d18;
  color:#e8eefc;
  font-family:Tahoma,Arial,sans-serif;
}
header{
  background:#111a2b;
  padding:20px;
  text-align:center;
  border-bottom:1px solid #26334c;
}
header h1{color:#38bdf8;margin:0 0 8px}
.container{max-width:950px;margin:auto;padding:15px}
.card{
  background:#111a2b;
  border:1px solid #26334c;
  border-radius:14px;
  padding:16px;
  margin-bottom:15px;
}
select,button{
  padding:12px;
  border-radius:9px;
  border:1px solid #334155;
  background:#1b2940;
  color:white;
  font-size:15px;
}
button{background:#0284c7;cursor:pointer}
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(140px,1fr));
  gap:12px;
}
.metric{
  background:#0b1424;
  border-radius:10px;
  padding:15px;
  text-align:center;
}
.metric small{color:#94a3b8}
.metric h3{margin:10px 0;color:#38bdf8}
.green{color:#22c55e!important}
.red{color:#ef4444!important}
#signal{
  text-align:center;
  font-size:24px;
  font-weight:bold;
  padding:18px;
}
canvas{max-height:350px}
footer{text-align:center;color:#64748b;padding:20px}
</style>
</head>

<body>

<header>
<h1>📊 تحلیل‌گر کریپتو</h1>
<p>Crypto Analyzer | تحلیل تکنیکال بازار</p>
</header>

<div class="container">

<div class="card">
<h3>انتخاب بازار</h3>

<select id="coin">
<option value="BTCUSDT">Bitcoin (BTC)</option>
<option value="ETHUSDT">Ethereum (ETH)</option>
<option value="BNBUSDT">BNB</option>
<option value="SOLUSDT">Solana</option>
<option value="XRPUSDT">XRP</option>
<option value="DOGEUSDT">Dogecoin</option>
<option value="ADAUSDT">Cardano</option>
<option value="AVAXUSDT">Avalanche</option>
</select>

<select id="tf">
<option value="1h">1 ساعت</option>
<option value="4h">4 ساعت</option>
<option value="1d">روزانه</option>
<option value="15m">15 دقیقه</option>
</select>

<button onclick="analyze()">تحلیل بازار</button>
<p id="status">آماده تحلیل</p>
</div>

<div class="card">
<h2 id="coinName">BTCUSDT</h2>
<h1 id="price">در حال دریافت قیمت...</h1>
<div class="grid">
<div class="metric">
<small>EMA 50</small>
<h3 id="ema50">-</h3>
</div>
<div class="metric">
<small>EMA 200</small>
<h3 id="ema200">-</h3>
</div>
<div class="metric">
<small>RSI</small>
<h3 id="rsi">-</h3>
</div>
<div class="metric">
<small>MACD</small>
<h3 id="macd">-</h3>
</div>
</div>
</div>

<div class="card">
<h3>نمودار قیمت</h3>
<canvas id="chart"></canvas>
</div>

<div class="card">
<h3>نتیجه تحلیل تکنیکال</h3>
<div id="signal">در انتظار تحلیل</div>
<p id="explain">اطلاعات بازار را دریافت کنید.</p>
</div>

<div class="card">
<h3>مدیریت ریسک پیشنهادی</h3>
<div class="grid">
<div class="metric">
<small>حد ضرر احتمالی</small>
<h3 id="sl">-</h3>
</div>
<div class="metric">
<small>هدف سود احتمالی</small>
<h3 id="tp">-</h3>
</div>
</div>
<p>این سطوح صرفاً محاسبات نمونه بر اساس قیمت هستند.</p>
</div>

</div>

<footer>
Crypto Analyzer | ابزار آموزشی تحلیل بازار
</footer>

<script>
let chart;

function ema(data,period){
  let k=2/(period+1);
  let result=[];
  let prev=data[0];

  for(let i=0;i<data.length;i++){
    prev=data[i]*k+prev*(1-k);
    result.push(prev);
  }
  return result;
}

function calculateRSI(data,period=14){
  let gains=0,losses=0;

  for(let i=data.length-period;i<data.length;i++){
    let diff=data[i]-data[i-1];
    if(diff>0) gains+=diff;
    else losses-=diff;
  }

  if(losses===0)return 100;

  let rs=gains/losses;
  return 100-(100/(1+rs));
}

async function analyze(){
  const coin=document.getElementById("coin").value;
  const tf=document.getElementById("tf").value;

  document.getElementById("status").innerText="در حال تحلیل...";

  try{
    const url=
    "https://api.binance.com/api/v3/klines?symbol="+
    coin+"&interval="+tf+"&limit=250";

    const response=await fetch(url);

    if(!response.ok)throw new Error("خطا در دریافت داده");

    const data=await response.json();

    const prices=data.map(x=>Number(x[4]));
    const labels=data.map(x=>
      new Date(x[0]).toLocaleDateString("fa-IR")
    );

    const last=prices[prices.length-1];

    const e50=ema(prices,50);
    const e200=ema(prices,200);

    const rsiValue=calculateRSI(prices);
    const macdLine=ema(prices,12);
    const signalLine=ema(macdLine,9);

    const macdValue=
    macdLine[macdLine.length-1]-
    signalLine[signalLine.length-1];

    document.getElementById("coinName").innerText=coin;

    document.getElementById("price").innerText=
    last.toLocaleString("en-US",{maximumFractionDigits:4})+" USDT";

    document.getElementById("ema50").innerText=
    e50[e50.length-1].toFixed(2);

    document.getElementById("ema200").innerText=
    e200[e200.length-1].toFixed(2);

    document.getElementById("rsi").innerText=
    rsiValue.toFixed(2);

    document.getElementById("macd").innerText=
    macdValue.toFixed(4);

    let signal="HOLD";
    let explanation="شرایط بازار برای ورود قطعی مناسب نیست.";

    if(last>e50[e50.length-1] &&
       e50[e50.length-1]>e200[e200.length-1] &&
       rsiValue>50 && rsiValue<70 && macdValue>0){

       signal="BUY";
       explanation="روند صعودی و مومنتوم مثبت مشاهده می‌شود.";
    }

    else if(last<e50[e50.length-1] &&
            e50[e50.length-1]<e200[e200.length-1] &&
            rsiValue<50 && rsiValue>30 && macdValue<0){

       signal="SELL";
       explanation="روند نزولی و مومنتوم منفی مشاهده می‌شود.";
    }

    document.getElementById("signal").innerText=signal;

    document.getElementById("signal").className=
    signal==="BUY"?"green":
    signal==="SELL"?"red":"";

    document.getElementById("explain").innerText=explanation;

    document.getElementById("sl").innerText=
    (last*0.98).toFixed(4);

    document.getElementById("tp").innerText=
    (last*1.04).toFixed(4);

    if(chart)chart.destroy();

    chart=new Chart(document.getElementById("chart"),{
      type:"line",
      data:{
        labels:labels,
        datasets:[
          {
            label:"قیمت",
            data:prices,
            borderColor:"#38bdf8",
            borderWidth:2,
            pointRadius:0
          },
          {
            label:"EMA 50",
            data:e50,
            borderColor:"#facc15",
            borderWidth:1,
            pointRadius:0
          },
          {
            label:"EMA 200",
            data:e200,
            borderColor:"#f472b6",
            borderWidth:1,
            pointRadius:0
          }
        ]
      },
      options:{
        responsive:true,
        interaction:{intersect:false},
        plugins:{
          legend:{
            labels:{color:"#e8eefc"}
          }
        },
        scales:{
          x:{ticks:{display:false}},
          y:{
            ticks:{color:"#94a3b8"},
            grid:{color:"#26334c"}
          }
        }
      }
    });

    document.getElementById("status").innerText=
    "تحلیل با موفقیت انجام شد";

  }catch(error){
    document.getElementById("status").innerText=
    "خطا: اتصال API را بررسی کنید.";
  }
}

analyze();
</script>

</body>
</html>
