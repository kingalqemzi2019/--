<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>خدمة وطني مسؤولية وفخر | مدرسة التفوق</title>
<style>
:root { --army-dark:#1b262c; --uae-green:#00843d; --uae-red:#ff0000; --gold:#d4af37; --bg:#fdfdfd; }
body { margin:0; font-family:'Segoe UI', Tahoma, sans-serif; background:var(--bg); color:#333; line-height:1.6; }
header { background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://upload.wikimedia.org/wikipedia/commons/thumb/c/cb/Flag_of_the_United_Arab_Emirates.svg/1200px-Flag_of_the_United_Arab_Emirates.svg.png'); background-size:cover; background-position:center; color:#fff; padding:80px 20px; border-bottom:8px solid var(--uae-green); }
.badge { background:var(--uae-green); padding:5px 15px; border-radius:20px; font-weight:bold; font-size:0.9rem; }
.container { max-width:1200px; margin:auto; padding:20px; }
.section-title { margin:50px 0 30px; font-size:2.2rem; color:var(--army-dark); position:relative; display:inline-block; }
.section-title::after { content:''; position:absolute; bottom:-10px; right:0; width:60%; height:5px; background:var(--uae-red); }

.grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:30px; }
.card { background:#fff; border-radius:20px; overflow:hidden; box-shadow:0 10px 30px rgba(0,0,0,0.1); cursor:pointer; transition:0.4s; border-bottom:5px solid #eee; }
.card:hover { transform:translateY(-10px); border-bottom:5px solid var(--uae-green); }
.card img { width:100%; height:250px; object-fit:cover; filter: contrast(1.1); }
.card-body { padding:25px; text-align:right; }
.card-body h3 { margin:0 0 15px; color:var(--uae-green); font-size:1.5rem; }

#panel { display:none; background:#fff; padding:40px; border-radius:25px; margin-top:40px; box-shadow:0 30px 60px rgba(0,0,0,0.2); border-right:15px solid var(--army-dark); text-align:right; }
.close-btn { background:var(--uae-red); color:#fff; border:none; padding:12px 25px; cursor:pointer; border-radius:10px; float:left; font-weight:bold; }
.panel-content h2 { color:var(--uae-green); font-size:2rem; margin-bottom:20px; }
.panel-text { font-size:1.3rem; line-height:2.2; color:#444; }

.quiz-container { background:#f1f2f6; border-radius:15px; padding:20px; margin-bottom:15px; border-right:5px solid var(--uae-red); display:flex; justify-content:space-between; align-items:center; }
.ans-btn { background:var(--army-dark); color:#fff; border:none; padding:10px 25px; border-radius:8px; cursor:pointer; margin-right:10px; font-weight:bold; }
.ans-btn:hover { background:var(--uae-green); }

footer { background:var(--army-dark); color:#fff; padding:60px 20px; margin-top:100px; text-align:center; }
</style>
</head>
<body>

<header>
  <span class="badge">مدرسة التفوق - قسم التربية الوطنية</span>
  <h1>خدمة وطني مسؤولية وفخر</h1>
  <p>بإشراف أ. محمد زايد | تنفيذ الطالب عمر وفريق العمل المتميز</p>
</header>

<div class="container">
  <h2 class="section-title">فريق العمل</h2>
  <div class="grid" id="teamGrid"></div>

  <h2 class="section-title">محاور المشروع الاستراتيجية</h2>
  <div class="grid" id="infoGrid"></div>

  <div id="panel">
    <button class="close-btn" onclick="document.getElementById('panel').style.display='none'">إغلاق ×</button>
    <div id="panelContent" class="panel-content"></div>
  </div>
</div>

<footer>
  <h3>مدرسة التفوق - 2026</h3>
  <p>جميع الحقوق محفوظة للفريق المنفذ للمشروع</p>
</footer>

<script>
// صور فريق العمل (روابط مستقرة جداً)
const team = [
  {n:'أ. محمد زايد',r:'المشرف العام',img:'https://cdn-icons-png.flaticon.com/512/906/906175.png'},
  {n:'عمر',r:'المطور التقني',img:'https://cdn-icons-png.flaticon.com/512/3135/3135715.png'},
  {n:'راشد',r:'باحث المحتوى',img:'https://cdn-icons-png.flaticon.com/512/2202/2202112.png'},
  {n:'حامد',r:'المنسق البصري',img:'https://cdn-icons-png.flaticon.com/512/4140/4140048.png'},
  {n:'سلطان',r:'معد الأسئلة',img:'https://cdn-icons-png.flaticon.com/512/4140/4140037.png'},
  {n:'حمد',r:'مدقق الجودة',img:'https://cdn-icons-png.flaticon.com/512/3135/3135768.png'}
];

// المحاور مع صور تعبيرية رسمية ومعلومات وافرة
const info = [
  {
    id:'i1',
    t:'مفهوم الخدمة والمسؤولية',
    img:'https://images.pexels.com/photos/9426313/pexels-photo-9426313.jpeg',
    d:`الخدمة الوطنية هي الواجب المقدس الذي يغرس قيم الولاء في نفوس الشباب.
    - غرس الروح الوطنية والانضباط.
    - تعزيز القدرات الدفاعية للدولة.
    - المسؤولية تجاه الوطن في السلم والحرب.
    - بناء جيل قوي ومثقف عسكرياً وفكرياً.`,
    src:'مصدر: هيئة الخدمة الوطنية والاحتياطية'
  },
  {
    id:'i2',
    t:'الولاء للقيادة والوطن',
    img:'https://images.pexels.com/photos/10444585/pexels-photo-10444585.jpeg',
    d:`الولاء هو الركيزة التي يقوم عليها استقرار المجتمع الإماراتي.
    - الوقوف صفاً واحداً خلف القيادة الرشيدة.
    - الاعتزاز بالعلم والهوية الوطنية.
    - تعميق قيم التسامح والسنع الإماراتي.
    - حماية سمعة الوطن في كل المحافل الدولية.`,
    src:'مصدر: وزارة التربية والتعليم'
  },
  {
    id:'i3',
    t:'حماية المقدرات والأمن',
    img:'https://images.pexels.com/photos/73821/military-salute-salute-military-service-uniform-73821.jpeg',
    d:`الأمن هو أمانة في عنق كل مواطن يعيش على أرض هذه الدولة.
    - الدفاع عن الحدود والمنشآت الحيوية.
    - الوعي بالأمن السيبراني وحماية المعلومات.
    - الحفاظ على المكتسبات التاريخية والاقتصادية.
    - التعاون مع الجهات الأمنية لحماية المجتمع.`,
    src:'مصدر: وزارة الداخلية'
  },
  {
    id:'i4',
    t:'رد الجميل والإنجاز',
    img:'https://images.pexels.com/photos/3184328/pexels-photo-3184328.jpeg',
    d:`رد الجميل هو المحرك الحقيقي للتميز والإبداع في خدمة الوطن.
    - التفوق العلمي لرفع مكانة الدولة عالمياً.
    - الإخلاص في العمل والابتكار المهني.
    - التطوع المجتمعي في الأزمات والمبادرات.
    - شكر الوطن بالعمل لا بالقول فقط.`,
    src:'مصدر: استراتيجية الإمارات للشباب'
  },
  {
    id:'quiz',
    t:'تحدي الـ 20 سؤالاً',
    img:'https://images.pexels.com/photos/356079/pexels-photo-356079.jpeg',
    d:'اختبر معلوماتك الوطنية في هذا التحدي التفاعلي الذي أعده فريق العمل بمدرسة التفوق.',
    src:'إشراف أ. محمد زايد'
  }
];

// الأسئلة الـ 20
const questions = [
  {q:"هل الخدمة الوطنية واجب مقدس؟", a:true}, {q:"هل الانتماء للوطن يكون بالعمل فقط؟", a:false},
  {q:"هل الدفاع عن الوطن شرف لكل مواطن؟", a:true}, {q:"هل الابتكار يخدم أمن الدولة؟", a:true},
  {q:"هل احترام العلم دليل على الولاء؟", a:true}, {q:"هل حماية المنشآت مسؤولية عسكرية فقط؟", a:false},
  {q:"هل التدريب العسكري يبني الشخصية؟", a:true}, {q:"هل الوحدة الوطنية سر قوتنا؟", a:true},
  {q:"هل التميز الدراسي رد للجميل؟", a:true}, {q:"هل نشر الشائعات يضعف المجتمع؟", a:true},
  {q:"هل مدرسة التفوق تفتخر بالوطن؟", a:true}, {q:"هل الأمن السيبراني جزء من الدفاع؟", a:true},
  {q:"هل خدمة الوطن تنتهي بانتهاء الدوام؟", a:false}, {q:"هل الحفاظ على البيئة واجب وطني؟", a:true},
  {q:"هل القيادة الرشيدة قدوتنا في العطاء؟", a:true}, {q:"هل الهوية الوطنية تعزز الفخر؟", a:true},
  {q:"هل العلم والعمل هما سلاح المواطن؟", a:true}, {q:"هل التضحية شرف للمواطن؟", a:true},
  {q:"هل التطوع واجب مجتمعي؟", a:true}, {q:"هل أنت فخور بكونك إماراتياً؟", a:true}
];

// بناء الواجهة
document.getElementById('teamGrid').innerHTML = team.map(m => `
  <div class="card" style="text-align:center">
    <img src="${m.img}" style="width:120px; height:120px; margin-top:20px; object-fit:contain">
    <div class="card-body"><h3>${m.n}</h3><p>${m.r}</p></div>
  </div>
`).join('');

document.getElementById('infoGrid').innerHTML = info.map(i => `
  <div class="card" onclick="show('${i.id}')">
    <img src="${i.img}" onerror="this.src='https://via.placeholder.com/400x250?text=محور+استراتيجي'">
    <div class="card-body"><h3>${i.t}</h3><p>عرض التفاصيل والمصادر الرسمية..</p></div>
  </div>
`).join('');

function show(id) {
  const panel = document.getElementById('panel');
  const content = document.getElementById('panelContent');
  panel.style.display = "block";
  const item = info.find(x => x.id === id);
  
  if(id === 'quiz') {
    let html = '<h2>تحدي الـ 20 سؤالاً وطنياً</h2>';
    questions.forEach((q, idx) => {
      html += `<div class="quiz-container"><p>${idx+1}. ${q.q}</p>
              <div><button class="ans-btn" onclick="check(${q.a}, true)">صح</button>
              <button class="ans-btn" onclick="check(${q.a}, false)">خطأ</button></div></div>`;
    });
    content.innerHTML = html;
  } else {
    content.innerHTML = `<h2>${item.t}</h2><p class="panel-text">${item.d}</p><div style="margin-top:20px; font-weight:bold; color:var(--uae-green)">📌 ${item.src}</div>`;
  }
  panel.scrollIntoView({behavior:'smooth'});
}

function check(correct, clicked) {
  if(correct === clicked) alert("إجابة صحيحة ✅ أحسنت يا بطل الوطن!");
  else alert("إجابة خاطئة ❌ حاول مرة أخرى، وطنك يستحق أن تعرف عنه أكثر.");
}
</script>
</body>
</html>
