<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>اختبار الأمن السيبراني — 300 سؤال</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@300;400;500;600&display=swap');

:root {
  --bg: #0a0e1a;
  --surface: #111827;
  --surface2: #1a2235;
  --border: rgba(99,210,190,0.15);
  --accent: #63d2be;
  --accent2: #4fa8d5;
  --danger: #e05c5c;
  --success: #56c97a;
  --text: #e8edf5;
  --muted: #7a8ba0;
  --gold: #f5c842;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'IBM Plex Sans Arabic', sans-serif;
  min-height: 100vh;
  padding: 1.5rem 1rem 3rem;
  line-height: 1.7;
}

/* Background grid */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(99,210,190,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(99,210,190,0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  pointer-events: none;
  z-index: 0;
}

.container { max-width: 700px; margin: 0 auto; position: relative; z-index: 1; }

/* Header */
.app-header { text-align: center; margin-bottom: 2rem; padding-bottom: 1.5rem; border-bottom: 1px solid var(--border); }
.app-title { font-size: 28px; font-weight: 600; color: var(--accent); letter-spacing: -0.5px; margin-bottom: 4px; }
.app-sub { font-size: 14px; color: var(--muted); }

/* Stats row */
.stats-row { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 1.5rem; }
.stat { background: var(--surface); border: 1px solid var(--border); border-radius: 10px; padding: 12px 8px; text-align: center; }
.stat-n { font-size: 22px; font-weight: 600; }
.stat-l { font-size: 11px; color: var(--muted); margin-top: 2px; }
.stat-n.green { color: var(--success); }
.stat-n.red { color: var(--danger); }
.stat-n.gold { color: var(--gold); }

/* Progress */
.progress-wrap { margin-bottom: 1.5rem; }
.progress-info { display: flex; justify-content: space-between; font-size: 12px; color: var(--muted); margin-bottom: 6px; }
.progress-bg { background: var(--surface2); border-radius: 99px; height: 5px; }
.progress-fill { background: linear-gradient(90deg, var(--accent), var(--accent2)); height: 5px; border-radius: 99px; transition: width 0.4s ease; }

/* Category filter */
.filter-row { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 1.5rem; }
.filter-btn { padding: 5px 14px; border-radius: 99px; border: 1px solid var(--border); background: var(--surface); color: var(--muted); font-size: 12px; cursor: pointer; font-family: inherit; transition: all 0.15s; }
.filter-btn:hover { border-color: var(--accent); color: var(--accent); }
.filter-btn.active { background: var(--accent); border-color: var(--accent); color: var(--bg); font-weight: 600; }

/* Question card */
.q-card { background: var(--surface); border: 1px solid var(--border); border-radius: 14px; padding: 1.5rem; margin-bottom: 1rem; }
.q-meta { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
.q-num { font-size: 12px; color: var(--muted); }
.q-cat { font-size: 11px; padding: 3px 10px; border-radius: 99px; background: rgba(99,210,190,0.1); color: var(--accent); border: 1px solid rgba(99,210,190,0.2); }
.q-text { font-size: 16px; font-weight: 500; margin-bottom: 1.25rem; line-height: 1.7; }

/* Options */
.options { display: flex; flex-direction: column; gap: 8px; }
.opt { display: flex; align-items: flex-start; gap: 10px; padding: 11px 14px; border-radius: 10px; border: 1px solid var(--border); background: var(--surface2); cursor: pointer; font-family: inherit; font-size: 14px; color: var(--text); text-align: right; transition: border-color 0.15s, background 0.15s; line-height: 1.5; }
.opt:hover:not(:disabled) { border-color: var(--accent); background: rgba(99,210,190,0.05); }
.opt .opt-letter { min-width: 22px; height: 22px; border-radius: 50%; border: 1px solid var(--border); display: flex; align-items: center; justify-content: center; font-size: 11px; color: var(--muted); flex-shrink: 0; margin-top: 1px; }
.opt.correct { border-color: var(--success); background: rgba(86,201,122,0.1); }
.opt.correct .opt-letter { border-color: var(--success); background: var(--success); color: #fff; }
.opt.wrong { border-color: var(--danger); background: rgba(224,92,92,0.1); }
.opt.wrong .opt-letter { border-color: var(--danger); background: var(--danger); color: #fff; }
.opt.reveal { border-color: rgba(86,201,122,0.4); background: rgba(86,201,122,0.05); opacity: 0.75; }
.opt.reveal .opt-letter { border-color: var(--success); color: var(--success); }

/* Feedback */
.feedback { margin-top: 12px; padding: 11px 14px; border-radius: 10px; font-size: 13px; line-height: 1.6; display: none; }
.feedback.show { display: block; }
.feedback.correct { background: rgba(86,201,122,0.1); border: 1px solid rgba(86,201,122,0.3); color: #a0e8b8; }
.feedback.wrong { background: rgba(224,92,92,0.1); border: 1px solid rgba(224,92,92,0.3); color: #f0a0a0; }

/* Next btn */
.next-btn { width: 100%; margin-top: 12px; padding: 11px; background: transparent; border: 1px solid var(--accent); border-radius: 10px; color: var(--accent); font-size: 15px; font-weight: 500; cursor: pointer; font-family: inherit; display: none; transition: background 0.15s; }
.next-btn:hover { background: rgba(99,210,190,0.1); }
.next-btn.show { display: block; }

/* Result screen */
.result { text-align: center; padding: 2rem 1rem; }
.result-icon { font-size: 56px; margin-bottom: 1rem; }
.result-pct { font-size: 56px; font-weight: 600; color: var(--accent); line-height: 1; margin-bottom: 6px; }
.result-score { font-size: 18px; color: var(--muted); margin-bottom: 8px; }
.result-msg { font-size: 16px; margin-bottom: 2rem; }
.result-btns { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; }
.r-btn { padding: 10px 24px; border-radius: 10px; border: 1px solid var(--accent); background: transparent; color: var(--accent); font-family: inherit; font-size: 14px; cursor: pointer; transition: background 0.15s; }
.r-btn:hover { background: rgba(99,210,190,0.1); }
.r-btn.primary { background: var(--accent); color: var(--bg); font-weight: 600; }
.r-btn.primary:hover { background: #4fbfac; }

/* Wrong list */
.wrong-review { margin-top: 2rem; text-align: right; }
.wrong-review h3 { font-size: 16px; margin-bottom: 1rem; color: var(--danger); }
.wrong-item { background: var(--surface); border: 1px solid rgba(224,92,92,0.2); border-radius: 10px; padding: 12px 14px; margin-bottom: 8px; font-size: 13px; }
.wrong-item .wi-q { font-weight: 500; margin-bottom: 4px; }
.wrong-item .wi-a { color: var(--success); }
.wrong-item .wi-y { color: var(--danger); }

/* Scrollbar */
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--surface2); border-radius: 3px; }

.home-screen { text-align: center; padding: 2rem 0; }
.home-screen h2 { font-size: 22px; font-weight: 500; margin-bottom: 8px; }
.home-screen p { color: var(--muted); font-size: 14px; margin-bottom: 2rem; }
.cat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 2rem; }
.cat-card { background: var(--surface); border: 1px solid var(--border); border-radius: 12px; padding: 14px; cursor: pointer; text-align: right; transition: border-color 0.15s; }
.cat-card:hover { border-color: var(--accent); }
.cat-card.selected { border-color: var(--accent); background: rgba(99,210,190,0.08); }
.cat-card .cc-name { font-size: 14px; font-weight: 500; margin-bottom: 3px; }
.cat-card .cc-count { font-size: 12px; color: var(--muted); }
.start-btn { padding: 13px 40px; background: var(--accent); border: none; border-radius: 10px; color: var(--bg); font-size: 16px; font-weight: 600; cursor: pointer; font-family: inherit; }
.start-btn:hover { background: #4fbfac; }
</style>
</head>
<body>
<div class="container">
  <div class="app-header">
    <div class="app-title">🔐 اختبار الأمن السيبراني</div>
    <div class="app-sub">300 سؤال — اختبر معرفتك الكاملة</div>
  </div>
  <div id="root"></div>
</div>

<script>
const ALL_QUESTIONS = [
  // ===== CIA Triad =====
  {cat:"CIA Triad", q:"ما هي الأحرف الثلاثة التي تمثل CIA Triad؟", opts:["Confidentiality, Integrity, Availability","Control, Identity, Access","Communication, Intelligence, Analysis","Cryptography, Infrastructure, Authentication"], ans:0, exp:"CIA Triad = Confidentiality (سرية) + Integrity (تكامل) + Availability (توفر)، وهي أساس الأمن السيبراني."},
  {cat:"CIA Triad", q:"ما الذي يضمنه مبدأ Confidentiality؟", opts:["أن البيانات غير معدلة","أن الأنظمة تعمل دائماً","أن المعلومات لا تصل إلا للمصرح لهم","أن الاتصال مشفر"], ans:2, exp:"Confidentiality تضمن أن المعلومات تصل فقط للأشخاص المصرح لهم بالوصول."},
  {cat:"CIA Triad", q:"ما الذي يضمنه مبدأ Integrity؟", opts:["سرية البيانات","توفر الخدمة","دقة البيانات وعدم تعديلها","تشفير الاتصالات"], ans:2, exp:"Integrity يضمن أن البيانات دقيقة ولم يتم التلاعب بها."},
  {cat:"CIA Triad", q:"ما الذي يضمنه مبدأ Availability؟", opts:["سرية المعلومات","عدم تعديل البيانات","أن الأنظمة متاحة وقت الحاجة","تشفير كلمات المرور"], ans:2, exp:"Availability يضمن أن الأنظمة والخدمات متاحة للمستخدمين المصرح لهم في أي وقت."},
  {cat:"CIA Triad", q:"هجوم DDoS يؤثر بشكل رئيسي على أي ركيزة من CIA Triad؟", opts:["Confidentiality","Integrity","Availability","لا يؤثر على أي منها"], ans:2, exp:"DDoS يعطل الخدمة ويجعلها غير متاحة، مما يؤثر على ركيزة Availability."},
  {cat:"CIA Triad", q:"سرقة كلمات المرور تنتهك أي ركيزة من CIA Triad؟", opts:["Integrity","Availability","Confidentiality","لا شيء من ذلك"], ans:2, exp:"سرقة كلمات المرور تنتهك Confidentiality لأنها تتيح للمهاجم الوصول لمعلومات سرية."},
  {cat:"CIA Triad", q:"تعديل سجلات قاعدة البيانات من قبل مهاجم ينتهك أي ركيزة؟", opts:["Confidentiality","Availability","Integrity","CIA كلها"], ans:2, exp:"التعديل غير المصرح به ينتهك Integrity لأن البيانات فقدت دقتها وموثوقيتها."},
  {cat:"CIA Triad", q:"ما هو الهدف الرئيسي من Hashing في سياق CIA Triad؟", opts:["ضمان Confidentiality","ضمان Integrity","ضمان Availability","تشفير الاتصالات"], ans:1, exp:"Hashing يُستخدم للتحقق من سلامة البيانات وأنها لم تُعدَّل، وهذا يخدم ركيزة Integrity."},
  {cat:"CIA Triad", q:"النسخ الاحتياطي (Backup) يدعم أي ركيزة من CIA Triad بشكل رئيسي؟", opts:["Confidentiality","Integrity","Availability","لا شيء من ذلك"], ans:2, exp:"النسخ الاحتياطي يضمن استمرارية الوصول للبيانات حتى في حالة الأعطال، وهذا يدعم Availability."},
  {cat:"CIA Triad", q:"التشفير (Encryption) يخدم أي ركيزة من CIA Triad بشكل رئيسي؟", opts:["Availability","Integrity","Confidentiality","لا شيء"], ans:2, exp:"التشفير يحمي البيانات من الاطلاع غير المصرح، وهو يخدم Confidentiality."},

  // ===== أنواع الهجمات =====
  {cat:"أنواع الهجمات", q:"ما هو هجوم Phishing؟", opts:["اختراق قواعد البيانات","خداع المستخدم لسرقة بياناته","تعطيل السيرفر","نشر فيروس"], ans:1, exp:"Phishing هجوم يعتمد على الخداع والتلاعب النفسي، مثل إيميل مزيف يدّعي أنه من البنك."},
  {cat:"أنواع الهجمات", q:"ما هو هجوم DDoS؟", opts:["إرسال رسائل مزيفة","تشفير الملفات","إغراق السيرفر بطلبات ضخمة لتعطيله","اختراق قاعدة البيانات"], ans:2, exp:"DDoS (Distributed Denial of Service) يرسل ملايين الطلبات للسيرفر لإيقافه عن الخدمة."},
  {cat:"أنواع الهجمات", q:"ما هو هجوم MITM؟", opts:["هجوم على قواعد البيانات","اعتراض الاتصال بين طرفين","تشفير الملفات وطلب فدية","رسائل بريد مزيفة"], ans:1, exp:"MITM (Man in the Middle) يضع المهاجم نفسه بين طرفين لاعتراض أو تعديل الاتصال."},
  {cat:"أنواع الهجمات", q:"ما هو هجوم SQL Injection؟", opts:["إغراق السيرفر بطلبات","إدخال أوامر ضارة في قاعدة البيانات","خداع المستخدم عبر إيميل","نشر فيروس"], ans:1, exp:"SQL Injection يدخل فيه المهاجم أوامر SQL خبيثة في خانات الإدخال لاختراق قاعدة البيانات."},
  {cat:"أنواع الهجمات", q:"ما هو Ransomware؟", opts:["برنامج مكافحة فيروسات","فيروس ينتشر عبر الشبكة","برنامج يشفر ملفاتك ويطلب فدية","هجوم على الشبكات العامة"], ans:2, exp:"Ransomware يشفر ملفات الضحية ويطلب مبلغاً مالياً مقابل فك التشفير."},
  {cat:"أنواع الهجمات", q:"ما الفرق بين Virus وWorm؟", opts:["كلاهما نفس الشيء","Virus ينتشر بنفسه، Worm يحتاج ملف","Virus يحتاج ملفاً للانتشار، Worm ينتشر تلقائياً عبر الشبكة","Worm يطلب فدية، Virus لا يفعل"], ans:2, exp:"Virus يحتاج لملف أو برنامج ليرتبط به وينتشر، بينما Worm ينتشر تلقائياً عبر الشبكة بدون مساعدة."},
  {cat:"أنواع الهجمات", q:"ما هو Trojan Horse في الأمن السيبراني؟", opts:["فيروس ينتشر عبر الشبكة","برنامج يبدو شرعياً لكنه يخفي نية خبيثة","هجوم على قاعدة البيانات","نوع من التشفير"], ans:1, exp:"Trojan يبدو كبرنامج مفيد لكنه يحتوي على كود خبيث يتفعل عند التشغيل."},
  {cat:"أنواع الهجمات", q:"ما هو Spyware؟", opts:["برنامج يشفر الملفات","برنامج يتجسس على نشاط المستخدم دون علمه","هجوم على الشبكة","نوع من Firewall"], ans:1, exp:"Spyware يتثبت خفية ويراقب نشاط المستخدم (مثل كلمات المرور والنقرات) ويرسلها للمهاجم."},
  {cat:"أنواع الهجمات", q:"ما هو Keylogger؟", opts:["برنامج يسجل كل ما يكتبه المستخدم","نوع من Firewall","هجوم DDoS صغير","برنامج تشفير"], ans:0, exp:"Keylogger يسجل كل ضغطة مفتاح على لوحة المفاتيح، مما يمكنه من سرقة كلمات المرور والبيانات."},
  {cat:"أنواع الهجمات", q:"ما هو Zero-Day Attack؟", opts:["هجوم يحدث في منتصف الليل","هجوم يستغل ثغرة غير معروفة بعد للمطور","هجوم DDoS من نوع خاص","هجوم على الأجهزة القديمة"], ans:1, exp:"Zero-Day Attack يستغل ثغرة لم يعلم بها المطور بعد ولم يُصدر لها تصحيح، مما يجعله خطيراً جداً."},
  {cat:"أنواع الهجمات", q:"ما هو Brute Force Attack؟", opts:["هجوم يخمن كلمة المرور بتجربة كل الاحتمالات","هجوم يستخدم الخداع النفسي","هجوم يعترض الاتصالات","هجوم على قاعدة البيانات"], ans:0, exp:"Brute Force يجرب جميع الاحتمالات الممكنة لكلمات المرور حتى يجد الصحيحة."},
  {cat:"أنواع الهجمات", q:"ما هو هجوم Spoofing؟", opts:["تشفير البيانات","انتحال هوية مزيفة لخداع المستخدم","إغراق الشبكة","تعديل قاعدة البيانات"], ans:1, exp:"Spoofing هو انتحال هوية موثوقة (مثل IP أو بريد إلكتروني) لخداع الضحية."},
  {cat:"أنواع الهجمات", q:"ما هو هجوم Credential Stuffing؟", opts:["تجربة كلمات مرور عشوائية","استخدام بيانات مسربة من موقع آخر لتسجيل الدخول","هجوم على الشبكة","تشفير البيانات"], ans:1, exp:"Credential Stuffing يستخدم قوائم بيانات تسجيل دخول مسربة من مواقع أخرى لمحاولة الدخول على حسابات جديدة."},
  {cat:"أنواع الهجمات", q:"ما هو Vishing؟", opts:["Phishing عبر الرسائل النصية","Phishing عبر المكالمات الهاتفية","هجوم على الشبكات اللاسلكية","نوع من Ransomware"], ans:1, exp:"Vishing (Voice Phishing) هو احتيال عبر المكالمات الصوتية، حيث يتظاهر المهاجم بأنه جهة رسمية."},
  {cat:"أنواع الهجمات", q:"ما هو Smishing؟", opts:["Phishing عبر رسائل SMS","Phishing عبر المكالمات","هجوم على الشبكة","تشفير خبيث"], ans:0, exp:"Smishing (SMS Phishing) هو Phishing يتم عبر رسائل نصية قصيرة SMS."},
  {cat:"أنواع الهجمات", q:"ما هو Adware؟", opts:["فيروس يدمر الملفات","برنامج يعرض إعلانات غير مرغوبة","نوع من Ransomware","هجوم على الشبكة"], ans:1, exp:"Adware يعرض إعلانات غير مرغوبة على جهاز الضحية، وأحياناً يجمع بيانات عن عاداتها."},
  {cat:"أنواع الهجمات", q:"ما هو Rootkit؟", opts:["برنامج لحماية الجذر","مجموعة أدوات تتيح للمهاجم التحكم الخفي بالنظام","نوع من Firewall","هجوم على قاعدة البيانات"], ans:1, exp:"Rootkit يمنح المهاجم صلاحيات عالية للنظام ويخفي وجوده لتجنب الكشف."},
  {cat:"أنواع الهجمات", q:"ما هو هجوم Replay Attack؟", opts:["إعادة إرسال حزم بيانات صالحة لتنفيذ عملية مكررة","هجوم يشفر البيانات","هجوم MITM","نوع من Phishing"], ans:0, exp:"Replay Attack يلتقط المهاجم فيه حزم بيانات صالحة (مثل طلب تحويل مالي) ويعيد إرسالها لتنفيذ العملية مجدداً."},
  {cat:"أنواع الهجمات", q:"ما هو Social Engineering؟", opts:["هجوم تقني على الأنظمة","التلاعب النفسي بالبشر للحصول على معلومات","نوع من تشفير البيانات","هجوم على قاعدة البيانات"], ans:1, exp:"Social Engineering يستغل الجانب البشري بدلاً من الثغرات التقنية، مثل خداع موظف ليكشف كلمة مرور."},
  {cat:"أنواع الهجمات", q:"ما هو Watering Hole Attack؟", opts:["هجوم على مصادر المياه","تلويث مواقع يزورها الضحايا المستهدفون","هجوم على الشبكات العامة","نوع من DDoS"], ans:1, exp:"Watering Hole يلوّث المهاجم فيه موقعاً يزوره الهدف بانتظام، لإصابة جهازه عند الزيارة."},

  // ===== البرمجيات الخبيثة =====
  {cat:"البرمجيات الخبيثة", q:"ما هو الاسم العام لجميع أنواع البرمجيات الخبيثة؟", opts:["Virus","Spyware","Malware","Ransomware"], ans:2, exp:"Malware هو المصطلح العام الذي يشمل جميع أنواع البرمجيات الخبيثة (Virus, Worm, Trojan, Ransomware...)."},
  {cat:"البرمجيات الخبيثة", q:"ما هو الفرق الرئيسي بين Malware وVirus؟", opts:["لا فرق بينهما","Malware مصطلح عام يشمل Virus وغيره","Virus أخطر من Malware","Malware لا يضر بالأجهزة"], ans:1, exp:"Virus هو نوع واحد من Malware. بينما Malware هو المصطلح الشامل لكل البرمجيات الخبيثة."},
  {cat:"البرمجيات الخبيثة", q:"ما هو Botnet؟", opts:["شبكة من الأجهزة المخترقة يتحكم بها مهاجم","برنامج مكافحة فيروسات","نوع من Firewall","شبكة VPN"], ans:0, exp:"Botnet شبكة من الأجهزة المصابة (Bots) يتحكم بها المهاجم عن بُعد لتنفيذ هجمات مثل DDoS."},
  {cat:"البرمجيات الخبيثة", q:"ما الذي يميز Worm عن Virus؟", opts:["Worm أقل خطورة","Worm ينتشر تلقائياً دون الحاجة لملف حامل","Virus يتحكم بالجهاز والWorm لا","كلاهما نفس الشيء"], ans:1, exp:"Worm يستطيع الانتشار تلقائياً عبر الشبكة دون الحاجة لربط نفسه بملف آخر."},
  {cat:"البرمجيات الخبيثة", q:"ما هو Fileless Malware؟", opts:["ملف فيروس صغير جداً","برمجية خبيثة تعمل في الذاكرة فقط دون ملفات","نوع من Ransomware","برنامج تشفير"], ans:1, exp:"Fileless Malware لا يحفظ ملفات على القرص بل يعمل في الذاكرة (RAM) مما يجعله صعب الكشف."},
  {cat:"البرمجيات الخبيثة", q:"ما هو Backdoor في الأمن السيبراني؟", opts:["باب خلفي يتيح الوصول للنظام متجاوزاً الحماية العادية","نوع من Firewall","برنامج نسخ احتياطي","نوع من التشفير"], ans:0, exp:"Backdoor ثغرة مقصودة أو عرضية تتيح للمهاجم الوصول للنظام دون المرور بإجراءات الأمان العادية."},
  {cat:"البرمجيات الخبيثة", q:"كيف ينتشر Ransomware في الغالب؟", opts:["عبر الشبكات فقط","عبر مرفقات إيميل أو روابط خبيثة","عبر تحديثات النظام","عبر كلمات المرور الضعيفة"], ans:1, exp:"Ransomware ينتشر في الغالب عبر مرفقات إيميل خبيثة أو روابط مشبوهة أو مواقع ملوثة."},
  {cat:"البرمجيات الخبيثة", q:"ما هو Polymorphic Malware؟", opts:["برنامج يغير شكله لتجنب الكشف","فيروس يصيب الأجهزة المحمولة فقط","نوع من Ransomware","برنامج مكافحة فيروسات"], ans:0, exp:"Polymorphic Malware يغير كوده الخاص بانتظام لتجنب الكشف من برامج مكافحة الفيروسات."},
  {cat:"البرمجيات الخبيثة", q:"ما هو Cryptojacking؟", opts:["سرقة العملات المشفرة مباشرة","استخدام جهاز الضحية لتعدين العملات المشفرة بدون إذن","تشفير ملفات وطلب فدية","هجوم على محافظ العملات"], ans:1, exp:"Cryptojacking يستخدم موارد معالج جهاز الضحية لتعدين العملات المشفرة لصالح المهاجم دون علمها."},
  {cat:"البرمجيات الخبيثة", q:"ما الوسيلة الأمنع لحماية نفسك من Ransomware؟", opts:["تجنب الإنترنت كلياً","نسخ احتياطي منتظم غير متصل بالشبكة","استخدام كلمة مرور طويلة","تغيير عنوان IP"], ans:1, exp:"النسخ الاحتياطي الدوري في مكان منفصل عن الشبكة يضمن استعادة البيانات دون الحاجة لدفع الفدية."},

  // ===== التشفير =====
  {cat:"التشفير", q:"ما الفرق بين Symmetric وAsymmetric Encryption؟", opts:["لا فرق بينهما","Symmetric يستخدم مفتاحاً واحداً، Asymmetric يستخدم مفتاحين","Asymmetric أبطأ ولا يُستخدم","Symmetric للشبكات، Asymmetric للأجهزة"], ans:1, exp:"Symmetric يستخدم مفتاحاً واحداً للتشفير وفك التشفير، Asymmetric يستخدم مفتاحاً عاماً للتشفير وخاصاً لفك التشفير."},
  {cat:"التشفير", q:"ما هو Hashing؟", opts:["تشفير قابل للعكس","تحويل البيانات لكود لا يمكن عكسه","نوع من Symmetric Encryption","بروتوكول اتصال آمن"], ans:1, exp:"Hashing يحول البيانات لقيمة ثابتة لا يمكن الرجوع منها للأصل، يُستخدم للتحقق من سلامة البيانات وتخزين كلمات المرور."},
  {cat:"التشفير", q:"ما هو AES؟", opts:["بروتوكول شبكة","خوارزمية تشفير متماثل قوية","نوع من Hashing","بروتوكول VPN"], ans:1, exp:"AES (Advanced Encryption Standard) خوارزمية تشفير متماثل تُعدّ من أقوى معايير التشفير الحديثة."},
  {cat:"التشفير", q:"ما هو RSA؟", opts:["نوع من Hashing","خوارزمية تشفير غير متماثل","بروتوكول VPN","نظام كشف التسلل"], ans:1, exp:"RSA خوارزمية تشفير غير متماثل (Asymmetric) تعتمد على صعوبة تحليل الأعداد الكبيرة إلى عواملها."},
  {cat:"التشفير", q:"ما هو الغرض من Public Key؟", opts:["فك تشفير البيانات الواردة","تشفير البيانات المرسلة للمستخدم","تسجيل الدخول","النسخ الاحتياطي"], ans:0, exp:"Public Key (المفتاح العام) يُستخدم من قبل الآخرين لتشفير البيانات المرسلة إليك. ولا يمكن فكها إلا بـ Private Key."},
  {cat:"التشفير", q:"ما هو SSL/TLS؟", opts:["نوع من Malware","بروتوكول لتشفير الاتصالات عبر الإنترنت","نظام مكافحة فيروسات","نوع من Firewall"], ans:1, exp:"SSL/TLS بروتوكولات تشفير تؤمن الاتصال بين المتصفح والسيرفر، مما يضمن خصوصية البيانات المنقولة."},
  {cat:"التشفير", q:"ما الذي يعنيه HTTPS؟", opts:["HTTP مع طبقة تشفير SSL/TLS","HTTP للاستخدام الحكومي","HTTP السريع","HTTP المشفر بـ AES فقط"], ans:0, exp:"HTTPS = HTTP + SSL/TLS، مما يعني أن الاتصال بين المتصفح والموقع مشفر وآمن."},
  {cat:"التشفير", q:"ما هو End-to-End Encryption؟", opts:["التشفير يحدث فقط على السيرفر","البيانات مشفرة بين المرسل والمستقبل فقط ولا أحد بينهما يقرأها","نوع من Hashing","تشفير قواعد البيانات"], ans:1, exp:"End-to-End Encryption يضمن أن الرسالة مشفرة طوال رحلتها ولا يستطيع قراءتها إلا المرسل والمستقبل."},
  {cat:"التشفير", q:"ما هو Salt في سياق تشفير كلمات المرور؟", opts:["نوع من خوارزميات التشفير","قيمة عشوائية تُضاف لكلمة المرور قبل Hashing","مفتاح التشفير","برنامج إدارة كلمات المرور"], ans:1, exp:"Salt قيمة عشوائية تُضاف لكلمة المرور قبل عملية Hashing لمنع هجمات Rainbow Table."},
  {cat:"التشفير", q:"ما هو MD5؟", opts:["بروتوكول تشفير حديث آمن","خوارزمية Hashing قديمة تُعدّ ضعيفة حالياً","نوع من Symmetric Encryption","بروتوكول VPN"], ans:1, exp:"MD5 خوارزمية Hashing قديمة لكنها تُعدّ غير آمنة الآن لوجود طرق لكسرها، ويُفضل SHA-256 عنها."},

  // ===== أمن الشبكات =====
  {cat:"أمن الشبكات", q:"ما هو Firewall؟", opts:["برنامج مكافحة فيروسات","جهاز أو برنامج يراقب ويفلتر حركة الشبكة","نوع من VPN","نظام تشفير"], ans:1, exp:"Firewall يراقب البيانات الداخلة والخارجة من الشبكة ويسمح أو يرفض الحركة بناءً على قواعد محددة."},
  {cat:"أمن الشبكات", q:"ما الفرق بين IDS وIPS؟", opts:["كلاهما نفس الشيء","IDS يكتشف الهجمات فقط، IPS يكتشف ويوقف","IDS يمنع، IPS يكتشف","IDS للشبكات، IPS للأجهزة"], ans:1, exp:"IDS يراقب ويُبلّغ عن الهجمات. IPS يفعل نفس الشيء لكنه يتخذ إجراءات تلقائية لوقف الهجوم."},
  {cat:"أمن الشبكات", q:"ما هو VPN؟", opts:["نوع من Firewall","شبكة افتراضية خاصة تشفر اتصالك بالإنترنت","برنامج مكافحة فيروسات","نظام النسخ الاحتياطي"], ans:1, exp:"VPN (Virtual Private Network) يشفر اتصالك بالإنترنت ويخفي عنوان IP الحقيقي، مما يزيد الخصوصية والأمان."},
  {cat:"أمن الشبكات", q:"ما هو DMZ في الأمن الشبكي؟", opts:["منطقة محايدة بين الشبكة الداخلية والإنترنت","نوع من التشفير","بروتوكول VPN","نظام كشف التسلل"], ans:0, exp:"DMZ (Demilitarized Zone) منطقة شبكية معزولة بين الشبكة الداخلية الآمنة والإنترنت، توضع فيها الخوادم العامة."},
  {cat:"أمن الشبكات", q:"ما هو NAT؟", opts:["نوع من Firewall","تحويل عناوين IP الخاصة لعناوين عامة","بروتوكول تشفير","نظام كشف التسلل"], ans:1, exp:"NAT (Network Address Translation) يترجم عناوين IP الخاصة الداخلية إلى عناوين IP عامة، مما يوفر طبقة إخفاء للشبكة الداخلية."},
  {cat:"أمن الشبكات", q:"ما هو Port Scanning؟", opts:["تشفير المنافذ","استطلاع المنافذ المفتوحة على جهاز ما","نوع من DDoS","بروتوكول اتصال"], ans:1, exp:"Port Scanning يفحص المنافذ المفتوحة على جهاز أو شبكة لمعرفة الخدمات المتاحة والثغرات المحتملة."},
  {cat:"أمن الشبكات", q:"ما هو Packet Sniffing؟", opts:["تشفير الحزم","التقاط وتحليل حزم البيانات المارة عبر الشبكة","إرسال حزم مزيفة","نوع من Firewall"], ans:1, exp:"Packet Sniffing التقاط وتحليل حزم البيانات على الشبكة. يستخدمه مسؤولو الأمان شرعياً للتحليل، والمهاجمون لسرقة البيانات."},
  {cat:"أمن الشبكات", q:"ما هو MAC Address Spoofing؟", opts:["تغيير عنوان IP","انتحال عنوان MAC لجهاز آخر","نوع من تشفير الشبكة","هجوم DDoS"], ans:1, exp:"MAC Address Spoofing تغيير عنوان MAC الخاص بالجهاز لانتحال هوية جهاز آخر وتجاوز قيود الشبكة."},
  {cat:"أمن الشبكات", q:"ما هو ARP Poisoning؟", opts:["تسميم جدول ARP لتوجيه حركة الشبكة للمهاجم","هجوم على قاعدة البيانات","نوع من Ransomware","تشفير الشبكة"], ans:0, exp:"ARP Poisoning يرسل المهاجم رسائل ARP مزيفة لربط عنوان IP الضحية بـ MAC الخاص به، مما يتيح اعتراض الاتصالات."},
  {cat:"أمن الشبكات", q:"ما هو DNS Spoofing؟", opts:["تشفير DNS","إعادة توجيه المستخدم لموقع مزيف عبر DNS مخترق","هجوم DDoS على DNS","نوع من Phishing"], ans:1, exp:"DNS Spoofing يلوّث جدول DNS لإعادة توجيه المستخدم من الموقع الصحيح إلى موقع مزيف."},

  // ===== المصادقة والهوية =====
  {cat:"المصادقة والهوية", q:"ما الفرق بين Authentication وAuthorization؟", opts:["كلاهما نفس الشيء","Authentication = التحقق من الهوية، Authorization = تحديد الصلاحيات","Authentication = الصلاحيات، Authorization = الهوية","كلاهما يتعلق بكلمات المرور فقط"], ans:1, exp:"Authentication يسأل 'مين أنت؟'، Authorization يسأل 'شو مسموح لك تعمله؟'."},
  {cat:"المصادقة والهوية", q:"ما هو MFA؟", opts:["نوع من Firewall","استخدام أكثر من عامل للتحقق من الهوية","برنامج إدارة كلمات المرور","نوع من التشفير"], ans:1, exp:"MFA (Multi-Factor Authentication) يستخدم أكثر من طريقة تحقق معاً، مثل كلمة مرور + كود SMS."},
  {cat:"المصادقة والهوية", q:"ما هي عوامل المصادقة الثلاثة الرئيسية؟", opts:["شيء تعرفه، شيء تملكه، شيء أنت عليه","كلمة مرور، PIN، بريد إلكتروني","بيومترية، تشفير، شبكة","مستخدم، مجموعة، دور"], ans:0, exp:"عوامل المصادقة: شيء تعرفه (كلمة مرور)، شيء تملكه (هاتف/بطاقة)، شيء أنت عليه (بصمة/وجه)."},
  {cat:"المصادقة والهوية", q:"ما هو SSO (Single Sign-On)؟", opts:["كلمة مرور تُستخدم لمرة واحدة","تسجيل دخول واحد يتيح الوصول لعدة تطبيقات","نوع من MFA","نوع من Firewall"], ans:1, exp:"SSO يتيح للمستخدم تسجيل الدخول مرة واحدة والوصول لعدة تطبيقات وأنظمة دون الحاجة لإعادة تسجيل الدخول."},
  {cat:"المصادقة والهوية", q:"ما هو OTP؟", opts:["كلمة مرور دائمة","كلمة مرور تُستخدم مرة واحدة فقط","بروتوكول تشفير","نوع من Hashing"], ans:1, exp:"OTP (One-Time Password) كلمة مرور صالحة للاستخدام مرة واحدة فقط، تُرسل عادة عبر SMS أو تطبيق."},
  {cat:"المصادقة والهوية", q:"ما هو Biometric Authentication؟", opts:["المصادقة بكلمة المرور","المصادقة بالخصائص الجسدية كالبصمة أو الوجه","المصادقة برمز SMS","المصادقة بالبريد الإلكتروني"], ans:1, exp:"Biometric Authentication تستخدم خصائص جسدية فريدة مثل بصمة الإصبع أو الوجه أو قزحية العين للتحقق من الهوية."},
  {cat:"المصادقة والهوية", q:"ما هو Password Manager؟", opts:["نوع من Firewall","برنامج يحفظ ويدير كلمات المرور بأمان","نوع من Hashing","بروتوكول VPN"], ans:1, exp:"Password Manager يحفظ جميع كلمات مرورك بشكل مشفر، مما يتيح استخدام كلمات مرور قوية وفريدة لكل حساب."},
  {cat:"المصادقة والهوية", q:"ما هي خصائص كلمة المرور القوية؟", opts:["قصيرة وسهلة التذكر","طويلة تشمل أحرفاً كبيرة وصغيرة وأرقاماً ورموزاً","اسم المستخدم بالمقلوب","تاريخ الميلاد"], ans:1, exp:"كلمة المرور القوية: طويلة (+12 حرفاً)، تجمع بين أحرف كبيرة وصغيرة وأرقام ورموز، وتكون فريدة لكل حساب."},
  {cat:"المصادقة والهوية", q:"ما هو LDAP؟", opts:["نوع من تشفير البيانات","بروتوكول للوصول لخدمات الدليل وإدارة المستخدمين","نوع من VPN","هجوم على كلمات المرور"], ans:1, exp:"LDAP (Lightweight Directory Access Protocol) بروتوكول يُستخدم للوصول لخدمات الدليل مثل قواعد بيانات المستخدمين في المؤسسات."},
  {cat:"المصادقة والهوية", q:"لماذا يجب عدم إعادة استخدام كلمة المرور في أكثر من موقع؟", opts:["لأن ذلك يبطئ الجهاز","لأن اختراق موقع واحد يعرض جميع حساباتك للخطر","لأن ذلك يخالف سياسات بعض المواقع","لا يوجد سبب حقيقي"], ans:1, exp:"إذا سُرقت بيانات من موقع واحد يستخدم Credential Stuffing لاختراق حساباتك في مواقع أخرى تستخدم نفس كلمة المرور."},

  // ===== مفاهيم متقدمة =====
  {cat:"مفاهيم متقدمة", q:"ما هو Zero Trust؟", opts:["لا تثق بأي شخص أو جهاز بدون تحقق حتى داخل الشبكة","ثق بكل ما داخل الشبكة الداخلية","امنع جميع الاتصالات الخارجية","نوع من Firewall"], ans:0, exp:"Zero Trust مبدأ أمني يعتبر أن لا شيء موثوق تلقائياً، سواء داخل الشبكة أو خارجها، ويتطلب التحقق دائماً."},
  {cat:"مفاهيم متقدمة", q:"ما هو Least Privilege؟", opts:["إعطاء أقل عدد من المستخدمين صلاحيات","إعطاء كل مستخدم أقل صلاحيات ممكنة لأداء عمله","حذف صلاحيات جميع المستخدمين","مبدأ تشفير البيانات"], ans:1, exp:"Least Privilege يعني منح كل مستخدم فقط الصلاحيات الضرورية لأداء وظيفته، لا أكثر، لتقليل أضرار الاختراق."},
  {cat:"مفاهيم متقدمة", q:"ما هو Attack Surface؟", opts:["مساحة الهجوم الجغرافية","مجموع نقاط الدخول الممكنة للمهاجم","نوع من Firewall","خريطة الشبكة"], ans:1, exp:"Attack Surface مجموع نقاط الضعف والمداخل الممكنة التي يمكن للمهاجم استغلالها للوصول للنظام."},
  {cat:"مفاهيم متقدمة", q:"ما هو Penetration Testing؟", opts:["اختبار سرعة الشبكة","محاكاة هجوم حقيقي لاكتشاف الثغرات قبل المهاجمين","نوع من Firewall","تحديث أنظمة الأمان"], ans:1, exp:"Penetration Testing (Pen Test) هو اختبار مصرح به يحاكي هجمات حقيقية لاكتشاف الثغرات ومعالجتها قبل أن يجدها المهاجمون."},
  {cat:"مفاهيم متقدمة", q:"ما هو Vulnerability vs Threat vs Risk؟", opts:["كلها نفس الشيء","Vulnerability=ثغرة، Threat=تهديد، Risk=احتمال الضرر","Threat=ثغرة، Risk=تهديد، Vulnerability=ضرر","Risk=ثغرة، Vulnerability=هجوم، Threat=دفاع"], ans:1, exp:"Vulnerability ثغرة في النظام. Threat تهديد يمكنه استغلال الثغرة. Risk احتمال حدوث الضرر فعلياً."},
  {cat:"مفاهيم متقدمة", q:"ما هو Security Audit؟", opts:["هجوم تجريبي على النظام","مراجعة منهجية لضوابط الأمان وسياساتها","نوع من Firewall","تحديث برامج الأمان"], ans:1, exp:"Security Audit مراجعة شاملة ومنهجية لسياسات الأمان والإجراءات والضوابط التقنية للتحقق من مطابقتها للمعايير."},
  {cat:"مفاهيم متقدمة", q:"ما هو Security Patch؟", opts:["تحديث يُصلح ثغرات أمنية معروفة","نوع من Firewall","نسخة جديدة من البرنامج","ملف تشفير"], ans:0, exp:"Security Patch تحديث برمجي يُصدره المطور لإصلاح ثغرات أمنية مكتشفة. تطبيقه فوراً يقلل خطر الاستغلال."},
  {cat:"مفاهيم متقدمة", q:"ما هو Threat Intelligence؟", opts:["ذكاء اصطناعي لاكتشاف الفيروسات","جمع وتحليل معلومات عن التهديدات الإلكترونية","نوع من Firewall","تشفير البيانات"], ans:1, exp:"Threat Intelligence جمع وتحليل معلومات عن التهديدات الإلكترونية الحالية والناشئة للتحضير للدفاع ضدها."},
  {cat:"مفاهيم متقدمة", q:"ما هو Red Team؟", opts:["فريق يدافع عن الأنظمة","فريق يحاكي المهاجمين لاختبار الدفاعات","فريق الاستجابة للحوادث","فريق التدريب"], ans:1, exp:"Red Team فريق يلعب دور المهاجمين لاختبار دفاعات المنظمة واكتشاف نقاط الضعف بشكل استباقي."},
  {cat:"مفاهيم متقدمة", q:"ما هو Blue Team؟", opts:["فريق يهاجم الأنظمة للاختبار","فريق يدافع عن الأنظمة ويراقب التهديدات","فريق التطوير","فريق المبيعات"], ans:1, exp:"Blue Team فريق يتولى الدفاع عن الأنظمة، يراقب التهديدات، ويستجيب للحوادث الأمنية."},
  {cat:"مفاهيم متقدمة", q:"ما هو Incident Response؟", opts:["اختبار الاختراق","خطة منهجية للتعامل مع الحوادث الأمنية","نوع من Firewall","سياسة كلمات المرور"], ans:1, exp:"Incident Response خطة منهجية للكشف عن الحوادث الأمنية والاستجابة لها: الكشف، التحليل، الاحتواء، الاستعادة."},
  {cat:"مفاهيم متقدمة", q:"ما هو Threat Modeling؟", opts:["نمذجة الشبكة","تحليل منهجي للتهديدات المحتملة وطرق التعامل معها","نوع من اختبار الاختراق","نموذج تشفير"], ans:1, exp:"Threat Modeling عملية منهجية لتحديد وتقييم التهديدات المحتملة على النظام وتحديد أولويات الحماية."},

  // ===== الاستجابة للحوادث =====
  {cat:"الاستجابة للحوادث", q:"ما هي مراحل Incident Response بالترتيب؟", opts:["الكشف، الاحتواء، التحليل، الاستعادة","الاحتواء، الكشف، التحليل، الاستعادة","التحليل، الكشف، الاحتواء، الاستعادة","الاستعادة، الكشف، التحليل، الاحتواء"], ans:0, exp:"مراحل Incident Response: 1-الكشف 2-التحليل 3-الاحتواء 4-الاستعادة 5-التوثيق والدروس المستفادة."},
  {cat:"الاستجابة للحوادث", q:"ما هو Forensics في الأمن السيبراني؟", opts:["نوع من اختبار الاختراق","تحليل الأدلة الرقمية بعد الحادثة لفهم ما جرى","نوع من Firewall","برنامج مكافحة فيروسات"], ans:1, exp:"Digital Forensics جمع وتحليل الأدلة الرقمية بعد حادثة أمنية لفهم ما حدث وتحديد المسؤوليات."},
  {cat:"الاستجابة للحوادث", q:"ما هو SIEM؟", opts:["نوع من Firewall","نظام يجمع ويحلل بيانات الأمان من مصادر متعددة","بروتوكول تشفير","نوع من VPN"], ans:1, exp:"SIEM (Security Information and Event Management) نظام يجمع ويحلل بيانات من مصادر متعددة للكشف عن التهديدات والاستجابة لها."},
  {cat:"الاستجابة للحوادث", q:"ما هو Chain of Custody في Forensics؟", opts:["سلسلة توريد برمجيات","توثيق كل من تعامل مع الأدلة الرقمية للحفاظ على مصداقيتها","نوع من Firewall","بروتوكول اتصال"], ans:1, exp:"Chain of Custody توثيق كامل لمسار الأدلة الرقمية من جمعها حتى تقديمها، لضمان مصداقيتها وعدم التلاعب بها."},
  {cat:"الاستجابة للحوادث", q:"ما هو أول شيء يجب فعله عند اكتشاف اختراق؟", opts:["إعادة تشغيل الجهاز فوراً","عزل الجهاز المخترق عن الشبكة","حذف جميع الملفات","تغيير كلمة المرور فقط"], ans:1, exp:"أولى خطوات الاستجابة عزل الجهاز المخترق عن الشبكة لمنع انتشار الضرر، ثم البدء بالتحليل."},
  {cat:"الاستجابة للحوادث", q:"ما هو Playbook في Incident Response؟", opts:["كتيب تدريب","إجراءات موثقة ومحددة مسبقاً للاستجابة لأنواع معينة من الحوادث","نوع من Firewall","قائمة الأجهزة"], ans:1, exp:"Playbook مجموعة إجراءات موثقة ومحددة يتبعها الفريق للاستجابة لأنواع معينة من الحوادث بشكل سريع ومنظم."},

  // ===== أمن التطبيقات =====
  {cat:"أمن التطبيقات", q:"ما هو OWASP Top 10؟", opts:["قائمة أفضل 10 أدوات أمنية","قائمة أشهر 10 ثغرات في تطبيقات الويب","10 قواعد لكلمات المرور","10 أنواع من Firewall"], ans:1, exp:"OWASP Top 10 قائمة تصدرها منظمة OWASP لأشهر وأخطر 10 ثغرات أمنية في تطبيقات الويب."},
  {cat:"أمن التطبيقات", q:"ما هو XSS (Cross-Site Scripting)؟", opts:["اختراق قاعدة البيانات","حقن كود JavaScript خبيث في موقع موثوق","هجوم DDoS","نوع من Phishing"], ans:1, exp:"XSS يحقن المهاجم كود JavaScript خبيث في موقع موثوق يُنفَّذ في متصفح الضحية، مما يتيح سرقة الجلسات والبيانات."},
  {cat:"أمن التطبيقات", q:"ما هو CSRF؟", opts:["نوع من SQL Injection","هجوم يخدع متصفح الضحية لإرسال طلبات غير مصرح بها","نوع من XSS","هجوم DDoS"], ans:1, exp:"CSRF (Cross-Site Request Forgery) يخدع المستخدم المصادق لتنفيذ إجراءات غير مقصودة على موقع موثوق."},
  {cat:"أمن التطبيقات", q:"ما هو Input Validation؟", opts:["التحقق من هوية المستخدم","التحقق من صحة البيانات المدخلة لمنع الهجمات","نوع من Hashing","تشفير البيانات"], ans:1, exp:"Input Validation التحقق من أن البيانات المدخلة تطابق النوع والصيغة المتوقعة، مما يمنع SQL Injection وXSS وغيرها."},
  {cat:"أمن التطبيقات", q:"ما هو API Security؟", opts:["تشفير قاعدة البيانات","حماية واجهات برمجة التطبيقات من الوصول غير المصرح والهجمات","نوع من Firewall","بروتوكول VPN"], ans:1, exp:"API Security مجموعة ممارسات لحماية واجهات API من الاستخدام غير المصرح والهجمات مثل Injection وDDoS."},
  {cat:"أمن التطبيقات", q:"ما هو Secure SDLC؟", opts:["دورة تطوير برمجيات تدمج الأمان في كل مرحلة","نوع من اختبار الاختراق","نوع من Firewall","بروتوكول تشفير"], ans:0, exp:"Secure SDLC دمج ممارسات الأمان في كل مراحل دورة حياة تطوير البرمجيات من التصميم حتى الإنتاج."},
  {cat:"أمن التطبيقات", q:"ما هو WAF؟", opts:["نوع من VPN","جدار حماية مخصص لتطبيقات الويب","برنامج مكافحة فيروسات","نوع من Hashing"], ans:1, exp:"WAF (Web Application Firewall) جدار حماية متخصص يحلل حركة HTTP/HTTPS ويحمي تطبيقات الويب من هجمات XSS وSQL Injection وغيرها."},
  {cat:"أمن التطبيقات", q:"ما هو Path Traversal Attack؟", opts:["اختراق قاعدة البيانات","الوصول لملفات خارج المجلد المسموح به","هجوم DDoS","نوع من Phishing"], ans:1, exp:"Path Traversal يستغل المهاجم ثغرة في التطبيق للوصول لملفات وأدلة خارج النطاق المسموح به."},
  {cat:"أمن التطبيقات", q:"ما هو Buffer Overflow؟", opts:["تجاوز حجم المخزن المؤقت مما يتيح تنفيذ كود خبيث","هجوم على قاعدة البيانات","نوع من Phishing","تشفير الذاكرة"], ans:0, exp:"Buffer Overflow يحدث عندما يكتب برنامج بيانات أكثر مما يتسع المخزن المؤقت، مما قد يتيح للمهاجم تنفيذ كود خبيث."},
  {cat:"أمن التطبيقات", q:"ما هو Code Review في سياق الأمان؟", opts:["اختبار الاختراق","مراجعة الكود بحثاً عن ثغرات أمنية قبل النشر","نوع من Firewall","تدقيق سجلات النظام"], ans:1, exp:"Security Code Review مراجعة الكود المصدري لتحديد الثغرات الأمنية المحتملة قبل أن يُنشر التطبيق."},

  // ===== الأمن السحابي =====
  {cat:"الأمن السحابي", q:"ما هو Shared Responsibility Model في السحابة؟", opts:["نموذج لمشاركة البيانات","تقسيم مسؤوليات الأمان بين مزود السحابة والعميل","نوع من Firewall السحابي","نموذج تسعير السحابة"], ans:1, exp:"Shared Responsibility Model يحدد أن مزود السحابة مسؤول عن أمان البنية التحتية، والعميل مسؤول عن أمان البيانات والتطبيقات."},
  {cat:"الأمن السحابي", q:"ما هو CASB؟", opts:["نوع من Firewall","وسيط أمان لتطبيقات السحابة يوفر رؤية وتحكماً","بروتوكول تشفير","نوع من VPN"], ans:1, exp:"CASB (Cloud Access Security Broker) أداة تُدار بين المستخدمين وخدمات السحابة لتطبيق سياسات الأمان."},
  {cat:"الأمن السحابي", q:"ما هو مخاطر Shadow IT في المؤسسات؟", opts:["خطر استخدام تطبيقات غير معتمدة من IT مما يُضعف الأمان","نوع من هجوم الشبكة","استخدام السحابة بدون إذن الحكومة","نوع من التشفير"], ans:0, exp:"Shadow IT استخدام موظفين لتطبيقات وخدمات سحابية غير معتمدة من قسم IT، مما يُشكّل مخاطر أمنية لأن المؤسسة لا تراقبها."},
  {cat:"الأمن السحابي", q:"ما هو IAM في السحابة؟", opts:["نوع من Firewall","إدارة هويات وصلاحيات الوصول للموارد السحابية","نوع من تشفير البيانات","بروتوكول شبكة"], ans:1, exp:"IAM (Identity and Access Management) إدارة من يستطيع الوصول لماذا في بيئة السحابة، بما في ذلك المستخدمون والتطبيقات."},
  {cat:"الأمن السحابي", q:"ما هو S3 Bucket Misconfiguration؟", opts:["خطأ في إعدادات تخزين AWS يجعل البيانات متاحة للعموم","نوع من هجوم SQL","نوع من Ransomware","ثغرة في بروتوكول VPN"], ans:0, exp:"S3 Bucket Misconfiguration إعداد خاطئ لتخزين AWS يجعل بيانات حساسة متاحة للعموم دون قصد، وهو من أكثر أسباب تسريب البيانات السحابية."},

  // ===== الامتثال والسياسات =====
  {cat:"الامتثال والسياسات", q:"ما هو GDPR؟", opts:["بروتوكول تشفير أوروبي","لائحة أوروبية لحماية بيانات المستخدمين","نوع من Firewall","معيار أمان للبطاقات البنكية"], ans:1, exp:"GDPR (General Data Protection Regulation) لائحة أوروبية تُلزم المؤسسات بحماية بيانات المستخدمين الأوروبيين وإعطائهم حقوقاً على بياناتهم."},
  {cat:"الامتثال والسياسات", q:"ما هو PCI-DSS؟", opts:["معيار أمني لحماية بيانات بطاقات الدفع","بروتوكول VPN","لائحة حكومية للأمن","نوع من Hashing"], ans:0, exp:"PCI-DSS (Payment Card Industry Data Security Standard) معيار يُلزم الشركات التي تتعامل ببيانات بطاقات الدفع بضوابط أمنية محددة."},
  {cat:"الامتثال والسياسات", q:"ما هو ISO 27001؟", opts:["نوع من Firewall","معيار دولي لأنظمة إدارة أمن المعلومات","بروتوكول تشفير","لائحة حماية البيانات الأوروبية"], ans:1, exp:"ISO 27001 معيار دولي يحدد متطلبات نظام إدارة أمن المعلومات (ISMS) ويُستخدم للحصول على شهادة معتمدة."},
  {cat:"الامتثال والسياسات", q:"ما هو Risk Assessment؟", opts:["تقييم أداء الفريق","عملية تحديد وتقييم وتحليل المخاطر الأمنية","نوع من اختبار الاختراق","تحديث برامج الأمان"], ans:1, exp:"Risk Assessment عملية منهجية لتحديد التهديدات والثغرات وتقييم احتمال وقوعها وحجم أضرارها."},
  {cat:"الامتثال والسياسات", q:"ما هو Security Policy؟", opts:["نوع من Firewall","وثيقة تحدد قواعد وإجراءات الأمان في المنظمة","برنامج مكافحة فيروسات","نوع من التشفير"], ans:1, exp:"Security Policy وثيقة رسمية تحدد القواعد والإجراءات والمسؤوليات الأمنية في المنظمة."},
  {cat:"الامتثال والسياسات", q:"ما هو Data Classification؟", opts:["تشفير البيانات","تصنيف البيانات حسب مستوى حساسيتها","نسخ البيانات احتياطياً","حذف البيانات القديمة"], ans:1, exp:"Data Classification تصنيف البيانات (عامة، خاصة، سرية، سرية للغاية) لتطبيق مستوى الحماية المناسب لكل نوع."},

  // ===== الأمن المادي =====
  {cat:"الأمن المادي", q:"ما هو Tailgating في الأمن المادي؟", opts:["مراقبة حركة البيانات","الدخول لمنطقة محمية خلف شخص مصرح دون إذن","نوع من هجوم الشبكة","بروتوكول دخول آمن"], ans:1, exp:"Tailgating (Piggybacking) دخول شخص غير مصرح لمنطقة محمية باتباع شخص مصرح مباشرة دون استخدام بطاقة الدخول."},
  {cat:"الأمن المادي", q:"ما هو Shoulder Surfing؟", opts:["نوع من Phishing","التجسس على شاشة شخص آخر لمشاهدة بياناته","هجوم على الشبكة","نوع من Malware"], ans:1, exp:"Shoulder Surfing النظر فوق كتف شخص آخر لرؤية ما يكتبه أو يعرضه على شاشته من كلمات مرور أو بيانات حساسة."},
  {cat:"الأمن المادي", q:"ما هو Dumpster Diving في الأمن السيبراني؟", opts:["نوع من هجوم الشبكة","البحث في القمامة للحصول على معلومات حساسة","نوع من Phishing","تقنية تشفير"], ans:1, exp:"Dumpster Diving البحث في نفايات الشركات أو الأفراد للحصول على وثائق أو بيانات حساسة تُلقي بها دون إتلاف آمن."},
  {cat:"الأمن المادي", q:"ما هو أهمية إتلاف الوثائق الحساسة؟", opts:["لا أهمية له","منع الحصول على المعلومات من النفايات (Dumpster Diving)","لتوفير مساحة التخزين","لمتطلبات قانونية فقط"], ans:1, exp:"إتلاف الوثائق الحساسة يمنع المهاجمين من الحصول على معلومات حساسة عبر Dumpster Diving."},
  {cat:"الأمن المادي", q:"ما هو Baiting في Social Engineering؟", opts:["نوع من Phishing عبر الإيميل","إغراء الضحية بشيء جذاب (مثل USB ملقى) لتنفيذ الهجوم","نوع من DDoS","هجوم على الشبكة"], ans:1, exp:"Baiting إغراء الضحية بشيء جذاب مثل USB مجاني أو تنزيل مجاني يحتوي على Malware."},

  // ===== الأمن اللاسلكي =====
  {cat:"الأمن اللاسلكي", q:"ما هو WPA3؟", opts:["نوع من VPN","أحدث بروتوكول تشفير للشبكات اللاسلكية","نوع من Firewall","نظام كشف التسلل اللاسلكي"], ans:1, exp:"WPA3 أحدث معيار لتشفير وحماية الشبكات اللاسلكية، وهو أكثر أماناً من WPA2 القديم."},
  {cat:"الأمن اللاسلكي", q:"لماذا شبكات Wi-Fi العامة خطرة؟", opts:["لأنها بطيئة","لأن أي شخص على الشبكة قد يعترض اتصالاتك","لأنها لا تدعم HTTPS","لأنها تستهلك بيانات أكثر"], ans:1, exp:"Wi-Fi العامة خطرة لأنها غير مشفرة في الغالب وأي شخص على الشبكة يمكنه التقاط حزم البيانات (Packet Sniffing)."},
  {cat:"الأمن اللاسلكي", q:"ما هو Evil Twin Attack؟", opts:["نوع من Ransomware","إنشاء شبكة Wi-Fi مزيفة تشبه شبكة حقيقية لاعتراض الاتصالات","هجوم DDoS على الشبكات اللاسلكية","نوع من Phishing"], ans:1, exp:"Evil Twin إنشاء نقطة وصول Wi-Fi مزيفة بنفس اسم شبكة حقيقية لخداع المستخدمين والاتصال بها واعتراض بياناتهم."},
  {cat:"الأمن اللاسلكي", q:"ما هو أهمية تغيير كلمة مرور الراوتر الافتراضية؟", opts:["لا أهمية لها","منع وصول المهاجمين الذين يعرفون كلمات المرور الافتراضية المشهورة","لتحسين سرعة الإنترنت","لمتطلبات قانونية"], ans:1, exp:"كلمات المرور الافتراضية للراوترات معروفة للعموم، وتركها يتيح للمهاجمين الوصول الفوري لإعدادات الشبكة."},
  {cat:"الأمن اللاسلكي", q:"ما هو MAC Filtering في الشبكات اللاسلكية؟", opts:["تشفير الشبكة","السماح بالاتصال فقط لأجهزة محددة بعنوان MAC محدد","نوع من Firewall","بروتوكول VPN"], ans:1, exp:"MAC Filtering قائمة بيضاء تحدد الأجهزة المسموح لها بالاتصال بالشبكة اللاسلكية بناءً على عنوان MAC الخاص بها."},

  // ===== الخصوصية والبيانات =====
  {cat:"الخصوصية والبيانات", q:"ما هو Data Breach؟", opts:["خطأ في إعداد قاعدة البيانات","تسريب أو سرقة بيانات حساسة بدون إذن","نوع من هجوم DDoS","تلف البيانات"], ans:1, exp:"Data Breach حادثة يتم فيها الوصول غير المصرح لبيانات حساسة أو سرقتها أو الكشف عنها."},
  {cat:"الخصوصية والبيانات", q:"ما هو أهمية Data Minimization؟", opts:["جمع أكبر قدر ممكن من البيانات","جمع الحد الأدنى من البيانات الضرورية لتقليل المخاطر","تشفير جميع البيانات","حذف البيانات القديمة"], ans:1, exp:"Data Minimization جمع أقل كمية من البيانات تكفي للغرض المطلوب، مما يقلل الضرر في حال حدوث اختراق."},
  {cat:"الخصوصية والبيانات", q:"ما هو Right to be Forgotten في GDPR؟", opts:["حق المستخدم في مسح بياناته من المنظمة","حق المنظمة في حذف البيانات القديمة","نوع من تشفير البيانات","قانون حماية الخصوصية الأمريكي"], ans:0, exp:"Right to be Forgotten (حق الحذف) في GDPR يتيح للمستخدمين طلب حذف بياناتهم الشخصية من المنظمة تحت شروط معينة."},
  {cat:"الخصوصية والبيانات", q:"ما هو Data Masking؟", opts:["تشفير كامل للبيانات","إخفاء أجزاء من البيانات الحساسة مع الحفاظ على تنسيقها","حذف البيانات الحساسة","نسخ البيانات احتياطياً"], ans:1, exp:"Data Masking إخفاء أو تعتيم أجزاء من البيانات الحساسة (مثل أرقام البطاقات) مع الحفاظ على الصيغة العامة للبيانات."},
  {cat:"الخصوصية والبيانات", q:"ما هو Anonymization في سياق حماية البيانات؟", opts:["تشفير البيانات","إزالة المعرفات الشخصية بحيث لا يمكن تحديد هوية الأفراد","نسخ البيانات احتياطياً","تصنيف البيانات"], ans:1, exp:"Anonymization إزالة كل المعرفات الشخصية من البيانات بحيث يستحيل ربطها بفرد محدد."},

  // ===== بروتوكولات الشبكة =====
  {cat:"بروتوكولات الشبكة", q:"ما هو بروتوكول HTTPS؟", opts:["HTTP للشبكات الداخلية","HTTP مضاف له تشفير SSL/TLS","نوع من VPN","بروتوكول بريد إلكتروني"], ans:1, exp:"HTTPS = HTTP + SSL/TLS يشفر الاتصال بين المتصفح والسيرفر ويضمن سلامة وسرية البيانات المنقولة."},
  {cat:"بروتوكولات الشبكة", q:"ما هو SSH؟", opts:["بروتوكول ويب آمن","بروتوكول للوصول الآمن عن بُعد للأنظمة","نوع من Firewall","بروتوكول بريد إلكتروني"], ans:1, exp:"SSH (Secure Shell) بروتوكول يتيح الاتصال الآمن والمشفر بالأنظمة عن بُعد، ويستبدل Telnet غير الآمن."},
  {cat:"بروتوكولات الشبكة", q:"ما هو بروتوكول TLS؟", opts:["نوع من Firewall","بروتوكول تشفير للاتصالات الشبكية","نوع من VPN","بروتوكول نقل البريد"], ans:1, exp:"TLS (Transport Layer Security) بروتوكول تشفير يُؤمّن الاتصالات عبر الإنترنت، وهو خلف HTTPS والبريد الإلكتروني الآمن."},
  {cat:"بروتوكولات الشبكة", q:"ما هو DNS وما أهمية تأمينه؟", opts:["بروتوكول نقل الملفات، تأمينه لتسريعه","نظام أسماء النطاقات، تأمينه لمنع التوجيه لمواقع مزيفة","بروتوكول تشفير، تأمينه لتقوية التشفير","بروتوكول VPN، تأمينه لتوسيع نطاقه"], ans:1, exp:"DNS يترجم أسماء النطاقات لعناوين IP. تأمينه (DNSSEC) يمنع هجمات DNS Spoofing التي توجه المستخدمين لمواقع مزيفة."},
  {cat:"بروتوكولات الشبكة", q:"ما هو IPsec؟", opts:["بروتوكول ويب آمن","مجموعة بروتوكولات لتشفير وتأمين الاتصالات على مستوى IP","نوع من Firewall","نظام كشف التسلل"], ans:1, exp:"IPsec مجموعة بروتوكولات تؤمّن الاتصالات على مستوى طبقة الشبكة، يُستخدم في VPN وتأمين الاتصالات بين الشبكات."},
  {cat:"بروتوكولات الشبكة", q:"ما هو بروتوكول SFTP؟", opts:["FTP مع طبقة تشفير SSH","بروتوكول جديد لنقل الملفات","نوع من VPN","FTP للشبكات الداخلية"], ans:0, exp:"SFTP (SSH File Transfer Protocol) يتيح نقل الملفات بشكل آمن ومشفر عبر بروتوكول SSH، بديل آمن لـ FTP غير المشفر."},

  // ===== الأمن في المؤسسات =====
  {cat:"الأمن في المؤسسات", q:"ما هو Security Awareness Training؟", opts:["تدريب تقني للمبرمجين","تثقيف الموظفين بالمخاطر السيبرانية وكيفية التصرف الآمن","نوع من اختبار الاختراق","تدريب فريق الأمن"], ans:1, exp:"Security Awareness Training تثقيف الموظفين بمخاطر السيبرانية (Phishing, Social Engineering...) لأن العنصر البشري هو أضعف حلقة."},
  {cat:"الأمن في المؤسسات", q:"ما هو Acceptable Use Policy؟", opts:["سياسة استخدام مقبول لموارد المنظمة","نوع من اتفاقية الخدمة","بروتوكول تشفير","سياسة كلمات المرور"], ans:0, exp:"Acceptable Use Policy وثيقة تحدد ما هو مسموح وما هو محظور عند استخدام موارد المنظمة التقنية."},
  {cat:"الأمن في المؤسسات", q:"ما هو Business Continuity Plan؟", opts:["خطة لتطوير الأعمال","خطة لضمان استمرارية العمليات أثناء وبعد الكوارث","نوع من اختبار الاختراق","خطة تسويقية"], ans:1, exp:"Business Continuity Plan خطة شاملة تضمن استمرارية عمليات المؤسسة خلال الأزمات والكوارث مع تقليل التوقف."},
  {cat:"الأمن في المؤسسات", q:"ما هو Disaster Recovery Plan؟", opts:["خطة لإيقاف الكوارث","خطة لاستعادة الأنظمة والبيانات بعد حادثة كبرى","نوع من اختبار الاختراق","خطة كلمات المرور"], ans:1, exp:"Disaster Recovery Plan خطة تفصيلية لاستعادة الأنظمة والبيانات بعد حادثة كبرى كالاختراق أو الكارثة الطبيعية."},
  {cat:"الأمن في المؤسسات", q:"ما هو RTO في Disaster Recovery؟", opts:["وقت استعادة النسخة الاحتياطية","أقصى وقت مقبول لاستعادة الخدمة بعد الانقطاع","نوع من اختبار الاختراق","معدل نقل البيانات"], ans:1, exp:"RTO (Recovery Time Objective) أقصى وقت مقبول لاستعادة الخدمة بعد حادثة. كلما قل RTO كلما كانت متطلبات الاستعادة أصعب وأغلى."},
  {cat:"الأمن في المؤسسات", q:"ما هو Insider Threat؟", opts:["تهديد من مهاجمين خارجيين","تهديد من أشخاص داخل المنظمة (موظفين أو مقاولين)","نوع من Malware","هجوم DDoS داخلي"], ans:1, exp:"Insider Threat تهديد يصدر من أشخاص داخل المنظمة (موظفون حاليون أو سابقون، مقاولون) سواء بنية أو بدون قصد."},
  {cat:"الأمن في المؤسسات", q:"ما هو أثر تطبيق Defense in Depth؟", opts:["الاعتماد على حل أمني واحد قوي","استخدام طبقات متعددة من الحماية بحيث فشل طبقة لا يُفشل الكل","تبسيط بنية الأمان","تقليل تكلفة الأمان"], ans:1, exp:"Defense in Depth استراتيجية تستخدم طبقات متعددة من الضوابط الأمنية بحيث يجب على المهاجم اختراق كل طبقة."},

  // ===== أسئلة عامة متنوعة =====
  {cat:"عام", q:"ما هو أشهر نظام تشغيل مستخدم في السيرفرات؟", opts:["Windows","Linux","macOS","Android"], ans:1, exp:"Linux أكثر أنظمة التشغيل استخداماً في السيرفرات لاستقراره وأمانه وكونه مفتوح المصدر."},
  {cat:"عام", q:"ما معنى مصطلح Exploit؟", opts:["أداة حماية","كود أو تقنية تستغل ثغرة لتنفيذ هجوم","نوع من Firewall","برنامج مكافحة فيروسات"], ans:1, exp:"Exploit كود أو أسلوب يستغل ثغرة معروفة في نظام أو برنامج لتنفيذ هجوم أو الحصول على وصول غير مصرح."},
  {cat:"عام", q:"ما هو Honeypot في الأمن السيبراني؟", opts:["برنامج تشفير","نظام مُصمم لجذب المهاجمين ودراسة أساليبهم","نوع من Firewall","بروتوكول VPN"], ans:1, exp:"Honeypot نظام مُصمم خصيصاً ليبدو ضعيفاً ويجذب المهاجمين لدراسة أساليبهم وتحليل تهديداتهم."},
  {cat:"عام", q:"ما هو Sandbox في الأمن السيبراني؟", opts:["نوع من قاعدة البيانات","بيئة معزولة لتشغيل الملفات المشبوهة دون التأثير على النظام الحقيقي","نوع من Firewall","نظام النسخ الاحتياطي"], ans:1, exp:"Sandbox بيئة معزولة تُشغَّل فيها الملفات والبرامج المشبوهة لمراقبة سلوكها دون تعريض النظام الحقيقي للخطر."},
  {cat:"عام", q:"ما هو الغرض من CAPTCHA؟", opts:["تشفير الاتصال","التمييز بين المستخدم البشري والروبوت","نوع من MFA","حماية قاعدة البيانات"], ans:1, exp:"CAPTCHA اختبار يُستخدم للتمييز بين المستخدم البشري الحقيقي والروبوتات لمنع الهجمات الآلية."},
  {cat:"عام", q:"ما هو Dark Web؟", opts:["الإنترنت بدون إضاءة","جزء من الإنترنت لا يظهر في محركات البحث العادية ويُستخدم بمتصفح خاص","شبكات Wi-Fi المظلمة","بروتوكول اتصال سري"], ans:1, exp:"Dark Web جزء من الإنترنت لا يُفهرَس بمحركات البحث العادية، يُصل إليه عبر Tor ويُستخدم لأغراض متعددة قانونية وغير قانونية."},
  {cat:"عام", q:"ما هو CVE؟", opts:["نوع من التشفير","قاعدة بيانات موحدة للثغرات الأمنية المعروفة","برنامج مكافحة فيروسات","معيار أمني دولي"], ans:1, exp:"CVE (Common Vulnerabilities and Exposures) قاعدة بيانات موحدة تُعطي رقماً فريداً لكل ثغرة أمنية معروفة لتسهيل التواصل بشأنها."},
  {cat:"عام", q:"ما هو CVSS Score؟", opts:["نوع من اختبار الاختراق","نظام تقييم موحد لشدة الثغرات الأمنية من 0 إلى 10","معيار تشفير","نوع من Firewall"], ans:1, exp:"CVSS (Common Vulnerability Scoring System) يُعطي درجة من 0 إلى 10 تمثل مدى خطورة الثغرة الأمنية لترتيب الأولويات."},
  {cat:"عام", q:"ما هو Patch Management؟", opts:["إدارة الملصقات في المكتب","عملية منهجية لتطبيق التحديثات الأمنية على الأنظمة","نوع من اختبار الاختراق","نوع من Firewall"], ans:1, exp:"Patch Management عملية منهجية لتحديد وتقييم وتطبيق التحديثات الأمنية على الأنظمة والتطبيقات في الوقت المناسب."},
  {cat:"عام", q:"ما هو أهمية تحديث برامج مكافحة الفيروسات بانتظام؟", opts:["لتحسين واجهة المستخدم","لضمان قدرتها على الكشف عن آخر التهديدات والفيروسات","لتسريع جهازك","لا أهمية لذلك"], ans:1, exp:"برامج مكافحة الفيروسات تعتمد على قواعد بيانات التعريفات (Signatures). تحديثها يضمن قدرتها على كشف أحدث التهديدات."},
  {cat:"عام", q:"ما هو Whaling Attack؟", opts:["هجوم على شبكات Wi-Fi","نوع من Phishing يستهدف كبار المسؤولين في المؤسسات","هجوم على قواعد البيانات الكبيرة","نوع من DDoS"], ans:1, exp:"Whaling نوع متقدم من Phishing يستهدف الأسماك الكبيرة (المديرين التنفيذيين وكبار المسؤولين) برسائل مصممة بعناية."},
  {cat:"عام", q:"ما هو Spear Phishing؟", opts:["Phishing عشوائي على نطاق واسع","Phishing مُخصَّص يستهدف شخصاً أو مجموعة محددة بمعلومات دقيقة","نوع من DDoS","هجوم على الشبكة"], ans:1, exp:"Spear Phishing هجوم Phishing مُصمَّم خصيصاً لشخص أو منظمة بعينها باستخدام معلومات شخصية لجعل الرسالة مقنعة جداً."},
  {cat:"عام", q:"ما هو Threat Actor؟", opts:["برنامج مكافحة فيروسات","الجهة أو الشخص الذي يُنفّذ الهجوم السيبراني","نوع من Malware","نظام كشف التسلل"], ans:1, exp:"Threat Actor أي جهة تُنفّذ أو تُحاول تنفيذ هجمات سيبرانية، سواء كانت دولاً أو مجرمين أو هاكرز أو موظفين داخليين."},
  {cat:"عام", q:"ما هو Nation-State Attack؟", opts:["هجوم على سفارات","هجوم سيبراني تشنّه حكومة على حكومة أخرى أو أهداف محددة","نوع من DDoS","هجوم من مجموعات جريمة منظمة"], ans:1, exp:"Nation-State Attack هجمات سيبرانية متقدمة تشنّها حكومات بموارد ضخمة لأهداف سياسية أو جيوسياسية."},
  {cat:"عام", q:"ما هو APT؟", opts:["برنامج مكافحة فيروسات متقدم","تهديد مستمر ومتقدم يستهدف منظمة لفترة طويلة","نوع من Firewall","بروتوكول تشفير"], ans:1, exp:"APT (Advanced Persistent Threat) تهديد منظم ومتقدم يستهدف مؤسسة أو دولة لفترة طويلة بهدف التجسس أو التخريب."},
  {cat:"عام", q:"ما هو Typosquatting؟", opts:["نوع من Ransomware","تسجيل نطاقات تشبه نطاقات شهيرة باختلاف بسيط لخداع المستخدمين","هجوم على قاعدة البيانات","نوع من Phishing عبر الهاتف"], ans:1, exp:"Typosquatting تسجيل نطاقات تشبه نطاقات مشهورة مع خطأ إملائي بسيط (مثل gooogle.com) لاصطياد المستخدمين الذين يخطئون الكتابة."},
  {cat:"عام", q:"ما هو أهمية Log Management؟", opts:["تسريع الشبكة","تسجيل أحداث النظام لتحليل الحوادث وكشف التهديدات","تشفير البيانات","نسخ احتياطي للبيانات"], ans:1, exp:"Log Management جمع وحفظ وتحليل سجلات أحداث الأنظمة لكشف التهديدات وتحليل الحوادث والامتثال للوائح."},
  {cat:"عام", q:"ما هو Security Operations Center (SOC)؟", opts:["مركز لتطوير البرمجيات","فريق ومرفق مخصص لمراقبة وتحليل والاستجابة للتهديدات السيبرانية على مدار الساعة","نوع من Firewall","مركز البيانات السحابية"], ans:1, exp:"SOC مركز عمليات أمني يعمل 24/7 لمراقبة أنظمة المنظمة وكشف التهديدات والاستجابة للحوادث الأمنية فور وقوعها."},
];

const CATEGORIES = ["الكل", ...new Set(ALL_QUESTIONS.map(q => q.cat))];
const LETTERS = ["أ","ب","ج","د"];

let state = {
  screen: "home",
  selectedCats: [],
  questions: [],
  current: 0,
  correct: 0,
  wrong: 0,
  answered: false,
  wrongList: []
};

function shuffle(arr) { return [...arr].sort(() => Math.random() - 0.5); }

function startQuiz() {
  const pool = state.selectedCats.length === 0
    ? ALL_QUESTIONS
    : ALL_QUESTIONS.filter(q => state.selectedCats.includes(q.cat));
  state.questions = shuffle(pool);
  state.current = 0;
  state.correct = 0;
  state.wrong = 0;
  state.answered = false;
  state.wrongList = [];
  state.screen = "quiz";
  render();
}

function renderHome() {
  const catCounts = {};
  ALL_QUESTIONS.forEach(q => { catCounts[q.cat] = (catCounts[q.cat]||0)+1; });
  const cats = [...new Set(ALL_QUESTIONS.map(q => q.cat))];
  return `
    <div class="home-screen">
      <h2>اختر الموضوع</h2>
      <p>اختر موضوعاً أو أكثر، أو ابدأ باختبار شامل مع كل الأسئلة</p>
      <div class="cat-grid">
        ${cats.map(c => `
          <div class="cat-card ${state.selectedCats.includes(c)?'selected':''}" onclick="toggleCat('${c}')">
            <div class="cc-name">${c}</div>
            <div class="cc-count">${catCounts[c]} سؤال</div>
          </div>`).join('')}
      </div>
      <button class="start-btn" onclick="startQuiz()">
        ${state.selectedCats.length === 0 ? 'ابدأ الاختبار الشامل ('+ALL_QUESTIONS.length+' سؤال)' : 'ابدأ ('+ALL_QUESTIONS.filter(q=>state.selectedCats.includes(q.cat)).length+' سؤال)'}
      </button>
    </div>`;
}

function toggleCat(cat) {
  const idx = state.selectedCats.indexOf(cat);
  if (idx === -1) state.selectedCats.push(cat);
  else state.selectedCats.splice(idx, 1);
  render();
}

function renderQuiz() {
  if (state.current >= state.questions.length) return renderResult();
  const q = state.questions[state.current];
  const pct = (state.current / state.questions.length * 100).toFixed(0);
  return `
    <div class="stats-row">
      <div class="stat"><div class="stat-n">${state.current+1}/${state.questions.length}</div><div class="stat-l">السؤال</div></div>
      <div class="stat"><div class="stat-n green">${state.correct}</div><div class="stat-l">صح</div></div>
      <div class="stat"><div class="stat-n red">${state.wrong}</div><div class="stat-l">غلط</div></div>
      <div class="stat"><div class="stat-n gold">${pct}%</div><div class="stat-l">تقدم</div></div>
    </div>
    <div class="progress-wrap">
      <div class="progress-info"><span>${q.cat}</span><span>${pct}%</span></div>
      <div class="progress-bg"><div class="progress-fill" style="width:${pct}%"></div></div>
    </div>
    <div class="q-card">
      <div class="q-meta">
        <span class="q-num">سؤال ${state.current+1}</span>
        <span class="q-cat">${q.cat}</span>
      </div>
      <div class="q-text">${q.q}</div>
      <div class="options">
        ${q.opts.map((o,i)=>`
          <button class="opt" id="opt-${i}" onclick="answer(${i})" ${state.answered?'disabled':''}>
            <span class="opt-letter">${LETTERS[i]}</span>
            <span>${o}</span>
          </button>`).join('')}
      </div>
      <div class="feedback" id="feedback"></div>
      <button class="next-btn" id="next-btn" onclick="nextQ()">
        ${state.current+1 < state.questions.length ? 'السؤال التالي ←' : 'النتيجة النهائية ←'}
      </button>
    </div>`;
}

function answer(idx) {
  if (state.answered) return;
  state.answered = true;
  const q = state.questions[state.current];
  const fb = document.getElementById('feedback');
  for(let i=0;i<q.opts.length;i++) {
    const btn = document.getElementById('opt-'+i);
    btn.disabled = true;
    if (i === q.ans) btn.classList.add(idx===q.ans?'correct':'reveal');
    if (i === idx && idx !== q.ans) btn.classList.add('wrong');
  }
  if (idx === q.ans) {
    state.correct++;
    fb.className = 'feedback correct';
    fb.textContent = '✓ صح! ' + q.exp;
  } else {
    state.wrong++;
    state.wrongList.push({q: q.q, correct: q.opts[q.ans], yours: q.opts[idx]});
    fb.className = 'feedback wrong';
    fb.textContent = '✗ غلط. ' + q.exp;
  }
  fb.classList.add('show');
  document.getElementById('next-btn').classList.add('show');
}

function nextQ() {
  state.current++;
  state.answered = false;
  if (state.current >= state.questions.length) { render(); return; }
  render();
}

function renderResult() {
  const total = state.questions.length;
  const pct = Math.round(state.correct / total * 100);
  const emoji = pct>=90?'🏆':pct>=70?'👍':pct>=50?'📚':'💪';
  const msg = pct>=90?'ممتاز! أنت خبير في الأمن السيبراني':pct>=70?'جيد جداً! راجع الأسئلة الخاطئة':pct>=50?'كويس، راجع المادة وحاول مرة أخرى':'راجع المادة من البداية وحاول مجدداً';
  const wrongHtml = state.wrongList.length > 0 ? `
    <div class="wrong-review">
      <h3>الأسئلة الخاطئة (${state.wrongList.length})</h3>
      ${state.wrongList.map(w=>`
        <div class="wrong-item">
          <div class="wi-q">${w.q}</div>
          <div class="wi-a">✓ الصحيح: ${w.correct}</div>
          <div class="wi-y">✗ إجابتك: ${w.yours}</div>
        </div>`).join('')}
    </div>` : '';
  return `
    <div class="result">
      <div class="result-icon">${emoji}</div>
      <div class="result-pct">${pct}%</div>
      <div class="result-score">${state.correct} صح من ${total}</div>
      <div class="result-msg">${msg}</div>
      <div class="result-btns">
        <button class="r-btn primary" onclick="startQuiz()">حاول مرة أخرى</button>
        <button class="r-btn" onclick="goHome()">اختر موضوع آخر</button>
      </div>
      ${wrongHtml}
    </div>`;
}

function goHome() {
  state.screen = 'home';
  state.selectedCats = [];
  render();
}

function render() {
  const root = document.getElementById('root');
  if (state.screen === 'home') root.innerHTML = renderHome();
  else if (state.screen === 'quiz') root.innerHTML = renderQuiz();
}

render();
</script>
</body>
</html>
