<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101827">
<title>Business Intelligence — Interactive Test Bank</title>
<style>
:root{--bg:#0b1220;--panel:#121d30;--panel2:#18263d;--text:#edf3ff;--muted:#9eacc4;--line:#2a3b56;--accent:#76a9ff;--accent2:#9c8cff;--good:#35c995;--bad:#ff6e7a;--gold:#f5c66a;--shadow:0 18px 55px #0005}
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(ellipse at 10% 0%,#1a2b49 0,transparent 42%),var(--bg);color:var(--text);font:15px/1.55 system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif}
button,select{font:inherit}button{cursor:pointer;border:0}
.app{max-width:1180px;margin:auto;padding:24px 18px 60px}
header{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:22px}
.brand{display:flex;gap:12px;align-items:center}
.logo{width:44px;height:44px;border-radius:14px;background:linear-gradient(135deg,var(--accent),var(--accent2));display:grid;place-items:center;color:#091322;font-weight:900;font-size:20px}
.brand h1{font-size:20px;margin:0;letter-spacing:-.5px}
.brand p{margin:2px 0 0;color:var(--muted);font-size:12px}
.header-actions{display:flex;gap:8px;flex-wrap:wrap}
.btn{padding:10px 14px;border-radius:11px;background:var(--panel2);color:var(--text);border:1px solid var(--line);font-weight:650}
.btn:hover{border-color:var(--accent)}
.btn.primary{background:linear-gradient(120deg,#5e94f4,#8875ee);border:0;color:white}
.btn.danger{color:#ffb4bb}
.btn.small{padding:7px 10px;font-size:13px}
.hero{display:grid;grid-template-columns:1.45fr .85fr;gap:16px;margin-bottom:16px}
.panel{background:linear-gradient(145deg,#152238,#111b2c);border:1px solid var(--line);border-radius:18px;padding:20px;box-shadow:var(--shadow)}
.hero h2{font-size:clamp(24px,4vw,34px);line-height:1.15;margin:0 0 10px;letter-spacing:-1px}
.hero p{color:var(--muted);margin:0 0 18px;max-width:650px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.stat{background:#0d1728;border:1px solid var(--line);border-radius:13px;padding:12px}
.stat strong{display:block;font-size:23px}
.stat span{font-size:11px;color:var(--muted);text-transform:uppercase;letter-spacing:.7px}
.progress-wrap{margin-top:16px}
.progress-label{display:flex;justify-content:space-between;color:var(--muted);font-size:12px;margin-bottom:7px}
.progress{height:9px;border-radius:20px;background:#26354d;overflow:hidden}
.progress i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--accent),var(--accent2));border-radius:20px;transition:width .3s}
.section-title{font-size:14px;text-transform:uppercase;letter-spacing:1.2px;color:#b6c5dd;margin:24px 2px 10px}
.controls{display:grid;grid-template-columns:repeat(4,1fr);gap:10px}
.control{background:var(--panel);border:1px solid var(--line);border-radius:13px;padding:12px}
.control label{display:block;color:var(--muted);font-size:11px;text-transform:uppercase;letter-spacing:.8px;margin-bottom:7px}
.control select{width:100%;background:#0d1728;color:var(--text);border:1px solid var(--line);padding:9px;border-radius:9px}
.lecture-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
.lecture{background:var(--panel);border:1px solid var(--line);border-radius:15px;padding:16px;display:flex;flex-direction:column;gap:9px}
.lecture .tag{color:var(--accent);font-size:11px;text-transform:uppercase;letter-spacing:1px;font-weight:800}
.lecture h3{font-size:16px;margin:0}
.lecture p{font-size:12px;color:var(--muted);margin:0;min-height:38px}
.lecture-foot{display:flex;justify-content:space-between;align-items:center;margin-top:auto;color:var(--muted);font-size:12px;gap:8px}
.badges{display:flex;gap:8px;flex-wrap:wrap}
.badge{border:1px solid var(--line);background:#0d1728;border-radius:30px;padding:7px 10px;font-size:12px;color:var(--muted)}
.badge.unlocked{color:#ffe09a;border-color:#80652c;background:#302714}
.view{display:none}
.view.active{display:block}
.quiz-top{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-bottom:14px}
.crumb{font-size:12px;color:var(--muted)}
.timer{font-variant-numeric:tabular-nums;font-weight:800;color:var(--gold);background:#302714;padding:8px 12px;border-radius:10px}
.question-card{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:clamp(17px,3vw,28px)}
.q-meta{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:16px}
.pill{border:1px solid var(--line);border-radius:30px;padding:5px 9px;color:var(--muted);font-size:11px}
.pill.level{color:#c7baff;border-color:#62578f}
.q-count{color:var(--muted);font-size:13px}
.question-card h2{font-size:clamp(19px,3vw,25px);line-height:1.4;margin:0 0 20px}
.answers{display:grid;gap:10px}
.answer{width:100%;text-align:left;background:#0d1728;border:1px solid var(--line);border-radius:12px;color:var(--text);padding:13px 15px;display:flex;gap:12px;align-items:flex-start;transition:.15s}
.answer:hover:not(:disabled){border-color:var(--accent);transform:translateY(-1px)}
.letter{width:25px;height:25px;flex:0 0 25px;border-radius:8px;background:#243550;display:grid;place-items:center;font-size:12px;font-weight:800}
.answer.correct{border-color:var(--good);background:#103328}
.answer.wrong{border-color:var(--bad);background:#3a202b}
.answer:disabled{cursor:default;opacity:1}
.feedback{display:none;margin-top:16px;border-radius:13px;padding:15px;background:#0d1728;border:1px solid var(--line)}
.feedback.show{display:block}
.feedback.good{border-color:#287d63}
.feedback.bad{border-color:#a34450}
.feedback h3{margin:0 0 6px;font-size:15px}
.feedback p{margin:5px 0;color:#c4d0e3;font-size:13px}
.citation{margin-top:10px!important;color:#9fb7db!important;font-size:11px!important;overflow-wrap:anywhere}
.quiz-actions{display:flex;justify-content:space-between;gap:10px;margin-top:17px}
.summary-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:16px 0}
.summary-stat{background:#0d1728;border:1px solid var(--line);border-radius:13px;padding:14px}
.summary-stat strong{font-size:22px;display:block}
.summary-stat span{font-size:11px;color:var(--muted);text-transform:uppercase}
.summary-card h2{margin:0}
.summary-card p{color:var(--muted)}
.report-list{display:grid;gap:12px}
.mistake{background:var(--panel);border:1px solid #643b48;border-radius:14px;padding:16px}
.mistake h3{margin:0 0 8px;font-size:15px}
.mistake p{margin:6px 0;color:#c5d0e1;font-size:13px}
.wrong-choice{color:#ff9da6!important}
.right-choice{color:#6de0b7!important}
.empty{padding:30px;text-align:center;color:var(--muted);background:var(--panel);border:1px dashed var(--line);border-radius:15px}
.hidden{display:none!important}
.muted{color:var(--muted)}
.topline{display:flex;align-items:center;justify-content:space-between;gap:12px;margin:18px 0 12px}
.topline h2{margin:0;font-size:21px}
@media(max-width:800px){
 .hero{grid-template-columns:1fr}
 .lecture-grid{grid-template-columns:1fr 1fr}
 .controls{grid-template-columns:1fr 1fr}
 .summary-grid{grid-template-columns:1fr 1fr}
}
@media(max-width:520px){
 .app{padding:16px 12px 40px}
 header{align-items:flex-start}
 .brand h1{font-size:17px}
 .header-actions .btn{padding:8px 9px;font-size:12px}
 .lecture-grid{grid-template-columns:1fr}
 .controls{grid-template-columns:1fr 1fr}
 .stats{gap:6px}
 .stat{padding:9px}
 .stat strong{font-size:19px}
 .quiz-actions{flex-direction:column-reverse}
 .quiz-actions button{width:100%}
 .summary-grid{grid-template-columns:1fr 1fr}
 .topline{align-items:flex-start;flex-direction:column}
}
</style>
</head>
<body>
<div class="app">
<header>
 <div class="brand">
  <div class="logo">BI</div>
  <div><h1>Business Intelligence Test Bank</h1><p>BIS401 · Interactive revision workspace</p></div>
 </div>
 <div class="header-actions">
  <button class="btn small" id="homeBtn">Dashboard</button>
  <button class="btn small" id="reportBtn">Revision Report <span id="wrongCount">0</span></button>
 </div>
</header>

<section id="dashboard" class="view active">
 <div class="hero">
  <div class="panel">
   <h2>Study smarter.<br>Know what you know.</h2>
   <p>Practice across all three uploaded lecture files. Choose a lecture, difficulty and question format, then get instant explanations with exact page or slide references.</p>
   <div class="stats">
    <div class="stat"><strong id="totalDone">0</strong><span>Answered</span></div>
    <div class="stat"><strong id="accuracy">—</strong><span>Accuracy</span></div>
    <div class="stat"><strong id="xp">0</strong><span>XP earned</span></div>
   </div>
   <div class="progress-wrap">
    <div class="progress-label"><span>Question bank progress</span><span id="progressText">0%</span></div>
    <div class="progress"><i id="progressBar"></i></div>
   </div>
  </div>
  <div class="panel">
   <div class="topline"><h2>Study streak</h2><span style="font-size:25px">🔥</span></div>
   <div class="stats">
    <div class="stat"><strong id="streak">0</strong><span>Current streak</span></div>
    <div class="stat"><strong id="mastered">0</strong><span>Mastered</span></div>
    <div class="stat"><strong id="missed">0</strong><span>Missed</span></div>
   </div>
   <div class="section-title" style="margin-top:18px">Achievements</div>
   <div class="badges" id="badges"></div>
  </div>
 </div>

 <div class="section-title">Quiz setup</div>
 <div class="controls">
  <div class="control">
   <label for="difficulty">Difficulty</label>
   <select id="difficulty"><option>Medium</option><option>Hard</option><option>All levels</option></select>
  </div>
  <div class="control">
   <label for="qtype">Question type</label>
   <select id="qtype"><option>All types</option><option>MCQ</option><option>True / False</option></select>
  </div>
  <div class="control">
   <label for="mode">Quiz mode</label>
   <select id="mode"><option>Study Mode</option><option>Exam Mode</option></select>
  </div>
  <div class="control">
   <label for="duration">Exam time</label>
   <select id="duration">
    <option value="10">10 minutes</option>
    <option value="15" selected>15 minutes</option>
    <option value="20">20 minutes</option>
    <option value="30">30 minutes</option>
   </select>
  </div>
 </div>

 <div class="section-title">Choose a lecture / topic</div>
 <div class="lecture-grid" id="lectureCards"></div>

 <div class="topline">
  <h2>Full course practice</h2>
  <button class="btn primary" id="allQuiz">Start all eligible questions →</button>
 </div>
 <p class="muted" style="font-size:12px">Exam Mode starts a countdown for the selected quiz. Study Mode has no timer. Answers are saved in this browser on this device.</p>
</section>

<section id="quizView" class="view">
 <div class="quiz-top">
  <div><div class="crumb" id="quizCrumb">Lecture</div><div class="q-count" id="qCount">Question 1</div></div>
  <div class="timer hidden" id="timer">15:00</div>
 </div>
 <div class="progress" style="margin-bottom:14px"><i id="quizProgress"></i></div>
 <div class="question-card">
  <div class="q-meta" id="qMeta"></div>
  <h2 id="questionText"></h2>
  <div class="answers" id="answers"></div>
  <div class="feedback" id="feedback"></div>
  <div class="quiz-actions">
   <button class="btn" id="quitQuiz">Exit quiz</button>
   <button class="btn primary" id="nextQuestion" disabled>Next question →</button>
  </div>
 </div>
</section>

<section id="summaryView" class="view">
 <div class="panel summary-card">
  <div class="topline">
   <div><div class="crumb">SECTION COMPLETE</div><h2 id="summaryTitle">Your results</h2></div>
   <div id="masteryBadge" class="badge unlocked">Mastery badge</div>
  </div>
  <p id="summaryMessage"></p>
  <div class="summary-grid">
   <div class="summary-stat"><strong id="sumScore">0%</strong><span>Score</span></div>
   <div class="summary-stat"><strong id="sumCorrect">0 / 0</strong><span>Correct</span></div>
   <div class="summary-stat"><strong id="sumWrong">0</strong><span>Incorrect</span></div>
   <div class="summary-stat"><strong id="sumTime">0:00</strong><span>Time taken</span></div>
  </div>
  <div class="progress-wrap">
   <div class="progress-label"><span>Accuracy</span><span id="sumAccuracy">0%</span></div>
   <div class="progress"><i id="sumBar"></i></div>
  </div>
  <div class="quiz-actions">
   <button class="btn" id="summaryHome">Back to dashboard</button>
   <button class="btn" id="summaryRetry">Practice this section again</button>
   <button class="btn primary" id="summaryMistakes">Practice incorrect questions again →</button>
  </div>
 </div>
</section>

<section id="reportView" class="view">
 <div class="topline">
  <div>
   <div class="crumb">PERSONAL REVISION</div>
   <h2>Revision Report</h2>
   <p class="muted" style="margin:4px 0 0;font-size:13px">Only questions you have answered incorrectly are shown here.</p>
  </div>
  <button class="btn" id="reportHome">← Dashboard</button>
 </div>
 <div id="reportSummary" class="stats" style="margin-bottom:14px"></div>
 <div id="reportItems" class="report-list"></div>
 <div class="topline">
  <button class="btn primary" id="retryWrong">Practice Incorrect Questions Again →</button>
  <button class="btn danger" id="clearProgress">Reset all saved progress</button>
 </div>
</section>
</div>

<script>
const FILES={
 l1:"Business Intelligence Course - Lec 01 - Introduction to Bussiness Intelligence Copy.pdf",
 l2:"Chapter 02 - Part 01 - Data Preprocessing _ Business Intelligence Course.pptx",
 l3:"Chapter 03 - Descriptive analysis Business Intelligence Course -.pdf"
};

const bank=[
/* LECTURE 1 — INTRODUCTION TO BUSINESS INTELLIGENCE */
{id:"1m1",lec:"Lecture 1 · Introduction to BI",topic:"BI foundations",diff:"Medium",type:"MCQ",q:"What is the main purpose of Business Intelligence (BI)?",opts:["To replace all human managers","To help business users make better decisions using data","To store only financial transactions","To design company logos"],a:1,e:"BI gathers, stores, accesses and analyzes data so business users can make better, fact-based decisions.",file:"l1",ref:"PDF page 18"},
{id:"1m2",lec:"Lecture 1 · Introduction to BI",topic:"Business decisions",diff:"Medium",type:"MCQ",q:"A company is deciding whether to enter a new market over the next five years. What type of decision is this?",opts:["Operational","Tactical","Strategic","Routine"],a:2,e:"Strategic decisions set the long-term goals and overall direction of an organization.",file:"l1",ref:"PDF page 15"},
{id:"1m3",lec:"Lecture 1 · Introduction to BI",topic:"DIKW hierarchy",diff:"Medium",type:"MCQ",q:"A report states: “Monthly product revenue was $15,000 in August, down 20% year over year.” This is an example of:",opts:["Raw data","Information","Knowledge","An action"],a:1,e:"The raw value has been processed and given context (month and comparison), so it is information.",file:"l1",ref:"PDF page 30"},
{id:"1m4",lec:"Lecture 1 · Introduction to BI",topic:"Analytics types",diff:"Medium",type:"MCQ",q:"Which analytics type answers the question “What will happen?”",opts:["Descriptive","Diagnostic","Predictive","Prescriptive"],a:2,e:"Predictive analytics uses historical and transactional data with statistical or machine-learning models to estimate future outcomes.",file:"l1",ref:"PDF page 32"},
{id:"1m5",lec:"Lecture 1 · Introduction to BI",topic:"BI applications",diff:"Medium",type:"MCQ",q:"A bank flags a payment because it is very different from a customer's normal behavior. Which BI application is being used?",opts:["Fraud detection and anomaly recognition","Dynamic pricing","Text mining","Data aggregation"],a:0,e:"The lecture describes real-time payment monitoring and comparison with normal behavior to flag unusual transactions.",file:"l1",ref:"PDF page 25"},
{id:"1m6",lec:"Lecture 1 · Introduction to BI",topic:"BI lifecycle",diff:"Medium",type:"MCQ",q:"Which phase comes first in the Business Intelligence process?",opts:["Data visualization","Data preparation","Business understanding","Interpret and make decision"],a:2,e:"The process begins with business understanding: clarify objectives and translate them into an analytics problem.",file:"l1",ref:"PDF page 33"},
{id:"1m7",lec:"Lecture 1 · Introduction to BI",topic:"BI foundations",diff:"Medium",type:"True / False",q:"BI combines data gathering, data storage, knowledge management and analytical tools.",opts:["True","False"],a:0,e:"This combination is part of the lecture's description of BI systems.",file:"l1",ref:"PDF page 18"},
{id:"1m8",lec:"Lecture 1 · Introduction to BI",topic:"Analytics types",diff:"Medium",type:"True / False",q:"Descriptive analytics primarily answers the question “Why did it happen?”",opts:["True","False"],a:1,e:"Descriptive analytics answers “What happened?” Diagnostic analytics investigates “Why did it happen?”.",file:"l1",ref:"PDF page 32"},
{id:"1h1",lec:"Lecture 1 · Introduction to BI",topic:"Analytics types",diff:"Hard",type:"MCQ",q:"An e-commerce platform finds that conversion fell by 15% and traces the cause to a broken payment page. Which analytics type is illustrated?",opts:["Descriptive","Diagnostic","Predictive","Prescriptive"],a:1,e:"The task is to investigate the root cause of an observed performance change. That is diagnostic analytics.",file:"l1",ref:"PDF page 32"},
{id:"1h2",lec:"Lecture 1 · Introduction to BI",topic:"OLTP vs OLAP",diff:"Hard",type:"MCQ",q:"Why are OLTP and OLAP commonly separated in an enterprise architecture?",opts:["OLAP is designed for transaction entry","Analytical queries can slow operational transactions if they compete for the same resources","OLTP cannot store records","OLAP is only for external data"],a:1,e:"The lecture explains workload contention: complex analytical queries can lock or burden operational databases and degrade transaction latency. OLTP handles transactions; OLAP handles analysis.",file:"l1",ref:"PDF pages 37–39"},
{id:"1h3",lec:"Lecture 1 · Introduction to BI",topic:"Data warehouse",diff:"Hard",type:"MCQ",q:"Which statement best distinguishes a Data Warehouse from OLAP?",opts:["A warehouse is the processing engine; OLAP is the storage layer","A warehouse is a centralized storage/infrastructure layer; OLAP is the multidimensional processing/query layer","They are two names for an operational database","OLAP stores raw point-of-sale transactions only"],a:1,e:"The lecture positions the Data Warehouse as the centralized storage and infrastructure layer, while OLAP provides high-speed multidimensional querying and analysis.",file:"l1",ref:"PDF page 44"},
{id:"1h4",lec:"Lecture 1 · Introduction to BI",topic:"Data types",diff:"Hard",type:"MCQ",q:"A social-network dataset contains user profiles as nodes and friend/follower links as edges. How is this data classified?",opts:["Time-series data","Spatial data","Network and graph data","Continuous quantitative data"],a:2,e:"Network/graph data is structured as nodes (data items) connected by edges (relationships).",file:"l1",ref:"PDF page 58"},
{id:"1h5",lec:"Lecture 1 · Introduction to BI",topic:"Decision levels",diff:"Hard",type:"True / False",q:"Allocating a marketing budget across digital and out-of-home channels is presented as an operational decision.",opts:["True","False"],a:1,e:"The lecture classifies channel budget allocation and product pricing as tactical decisions. Operational decisions are day-to-day activities such as inventory and shift scheduling.",file:"l1",ref:"PDF page 16"},
{id:"1h6",lec:"Lecture 1 · Introduction to BI",topic:"DIKW hierarchy",diff:"Hard",type:"True / False",q:"Knowledge combines information with expertise, experience, skills and values to guide action.",opts:["True","False"],a:0,e:"Knowledge is actionable intelligence created by evaluating information with human expertise and experience; it answers how and why.",file:"l1",ref:"PDF page 29"},
{id:"1h7",lec:"Lecture 1 · Introduction to BI",topic:"BI multidisciplinary",diff:"Hard",type:"True / False",q:"The lecture presents BI as a field combining computer science, AI and machine learning, statistics and mathematics, and a knowledge domain.",opts:["True","False"],a:0,e:"These are the four areas shown in the multidisciplinary BI diagram.",file:"l1",ref:"PDF page 27"},
{id:"1h8",lec:"Lecture 1 · Introduction to BI",topic:"Data warehouse",diff:"Hard",type:"True / False",q:"A key Data Warehouse benefit is preserving cumulative historical data for long-term trend analysis.",opts:["True","False"],a:0,e:"The lecture contrasts operational systems that may overwrite or purge records with a warehouse that stores cumulative, non-volatile history.",file:"l1",ref:"PDF page 45"},

/* LECTURE 2 — DATA PREPROCESSING */
{id:"2m1",lec:"Lecture 2 · Data Preprocessing",topic:"EDA",diff:"Medium",type:"MCQ",q:"What is the main purpose of Exploratory Data Analysis (EDA)?",opts:["Deploy a final model immediately","Understand data characteristics, patterns, anomalies and quality before formal modeling","Delete every unusual observation","Convert all columns to text"],a:1,e:"EDA is an early analysis step used to understand the dataset, discover patterns, detect outliers, check assumptions and evaluate data quality.",file:"l2",ref:"Slide 10"},
{id:"2m2",lec:"Lecture 2 · Data Preprocessing",topic:"Data quality",diff:"Medium",type:"MCQ",q:"A customer's email field is NULL. Which data-quality dimension is affected?",opts:["Accuracy","Completeness","Uniqueness","Timeliness"],a:1,e:"Completeness measures whether required values are present. A missing email is a completeness problem.",file:"l2",ref:"Slide 18"},
{id:"2m3",lec:"Lecture 2 · Data Preprocessing",topic:"Missing values",diff:"Medium",type:"MCQ",q:"Which missing-data mechanism means the probability of a value being missing is independent of both observed and unobserved values?",opts:["MCAR","MAR","MNAR","MICE"],a:0,e:"MCAR means Missing Completely at Random. Missingness is independent of the observed features and the missing values themselves.",file:"l2",ref:"Slide 29"},
{id:"2m4",lec:"Lecture 2 · Data Preprocessing",topic:"Imputation",diff:"Medium",type:"MCQ",q:"Which imputation method is usually suitable for a categorical variable?",opts:["Mean","Mode","Standard deviation","IQR"],a:1,e:"Mode imputation replaces missing categorical values with the most frequent category.",file:"l2",ref:"Slide 40"},
{id:"2m5",lec:"Lecture 2 · Data Preprocessing",topic:"Outliers",diff:"Medium",type:"MCQ",q:"What does a box-and-whisker plot visually summarize?",opts:["Only the mean","Several descriptive statistics about a dataset","Only categorical labels","The order of database transactions"],a:1,e:"The slides describe a box plot as a graphical illustration of several descriptive statistics for a dataset.",file:"l2",ref:"Slide 53"},
{id:"2m6",lec:"Lecture 2 · Data Preprocessing",topic:"Data similarity",diff:"Medium",type:"MCQ",q:"Why is data similarity important for clustering?",opts:["It helps group homogeneous or similar data points","It removes the need for data","It guarantees causation","It converts numeric data to dates"],a:0,e:"Similarity or distance measures are used by clustering methods such as K-Means, Hierarchical Clustering and DBSCAN to group similar points.",file:"l2",ref:"Slide 77"},
{id:"2m7",lec:"Lecture 2 · Data Preprocessing",topic:"Data cleaning",diff:"Medium",type:"True / False",q:"An outlier is always a data-entry error and should always be deleted.",opts:["True","False"],a:1,e:"The slides emphasize that an outlier may be a genuine extreme observation or an unusual event. It should be investigated, not automatically removed.",file:"l2",ref:"Slide 52"},
{id:"2m8",lec:"Lecture 2 · Data Preprocessing",topic:"Data quality",diff:"Medium",type:"True / False",q:"Data quality includes accuracy, completeness, consistency, validity, uniqueness and timeliness.",opts:["True","False"],a:0,e:"These are the six data-quality dimensions listed in the lecture.",file:"l2",ref:"Slide 17"},
{id:"2h1",lec:"Lecture 2 · Data Preprocessing",topic:"Missing mechanisms",diff:"Hard",type:"MCQ",q:"A survey response is missing more often for people with low income because those respondents are less likely to disclose income. Which mechanism best matches missingness depending on the unobserved value itself?",opts:["MCAR","MAR","MNAR","Listwise deletion"],a:2,e:"MNAR (Missing Not at Random) occurs when the probability of missingness depends directly on the missing value itself or an unmeasured latent factor.",file:"l2",ref:"Slide 29"},
{id:"2h2",lec:"Lecture 2 · Data Preprocessing",topic:"Missing-data methods",diff:"Hard",type:"MCQ",q:"A dataset has a small amount of missing data, assumed MCAR. Which deletion method removes an entire row if any value is missing?",opts:["Pairwise deletion","Listwise deletion","Column deletion","MICE"],a:1,e:"Listwise deletion removes the entire observation/row if it contains any missing value. The slide notes it may be used when missingness is very small and assumed MCAR.",file:"l2",ref:"Slide 35"},
{id:"2h3",lec:"Lecture 2 · Data Preprocessing",topic:"Outlier detection",diff:"Hard",type:"MCQ",q:"In the IQR method, how is the interquartile range calculated?",opts:["Q1 + Q3","Q3 − Q1","Maximum − minimum","Mean ÷ median"],a:1,e:"IQR is the difference between the third quartile and first quartile. The slides use it to calculate lower and upper outlier boundaries.",file:"l2",ref:"Slides 58–61"},
{id:"2h4",lec:"Lecture 2 · Data Preprocessing",topic:"Data transformation",diff:"Hard",type:"MCQ",q:"A company creates a new feature, “customer lifetime value,” from several existing customer attributes. Which transformation concept does this illustrate?",opts:["Feature construction","Listwise deletion","Data duplication","Outlier removal"],a:0,e:"Feature/attribute construction creates a new feature from existing attributes to represent useful information for analysis.",file:"l2",ref:"Slide 69"},
{id:"2h5",lec:"Lecture 2 · Data Preprocessing",topic:"Missing mechanisms",diff:"Hard",type:"True / False",q:"Under MAR, missingness depends on observed variables, but after controlling for those observed variables it is conditionally independent of the unobserved missing value.",opts:["True","False"],a:0,e:"This is the defining distinction of MAR in the lecture's three-mechanism taxonomy.",file:"l2",ref:"Slide 29"},
{id:"2h6",lec:"Lecture 2 · Data Preprocessing",topic:"Imputation",diff:"Hard",type:"True / False",q:"MICE creates several datasets with different imputed values and combines the results.",opts:["True","False"],a:0,e:"Multiple Imputation by Chained Equations is described as generating several datasets with different imputed values and combining results.",file:"l2",ref:"Slide 35"},
{id:"2h7",lec:"Lecture 2 · Data Preprocessing",topic:"Data quality",diff:"Hard",type:"True / False",q:"If the same customer appears twice with the same Customer ID when duplicates are not intended, the problem concerns uniqueness.",opts:["True","False"],a:0,e:"Uniqueness means each entity should be represented only once when duplicates are not intended.",file:"l2",ref:"Slide 18"},
{id:"2h8",lec:"Lecture 2 · Data Preprocessing",topic:"Data similarity",diff:"Hard",type:"True / False",q:"Time-series observations are dependency-oriented because successive values collected over time may be related.",opts:["True","False"],a:0,e:"The lecture identifies time series as dependency-oriented data because sequential observations can have implicit relationships.",file:"l2",ref:"Slides 8–9"},

/* LECTURE 3 — DESCRIPTIVE ANALYSIS */
{id:"3m1",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of center",diff:"Medium",type:"MCQ",q:"Which measure of central tendency is calculated by adding all observations and dividing by the number of observations?",opts:["Median","Mode","Mean","Range"],a:2,e:"The mean is the sum of the observations divided by the number of observations. It is also interpreted as the balance point.",file:"l3",ref:"PDF page 9"},
{id:"3m2",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of center",diff:"Medium",type:"MCQ",q:"What is the median of the ordered values 2, 4, 6, 8, 10?",opts:["4","6","7","8"],a:1,e:"There are five values (an odd number), so the median is the exact middle value: 6.",file:"l3",ref:"PDF page 16"},
{id:"3m3",lec:"Lecture 3 · Descriptive Analysis",topic:"Variability",diff:"Medium",type:"MCQ",q:"Which measure describes the difference between the maximum and minimum values?",opts:["Range","Mode","Median","Correlation"],a:0,e:"Range is the maximum value minus the minimum value. It is simple but depends only on two observations.",file:"l3",ref:"PDF page 34"},
{id:"3m4",lec:"Lecture 3 · Descriptive Analysis",topic:"Association",diff:"Medium",type:"MCQ",q:"What does a positive covariance generally indicate?",opts:["The variables tend to move in opposite directions","The variables tend to move in the same direction","There is always a causal relationship","The variables are identical"],a:1,e:"Positive covariance means that when X increases, Y also tends to increase.",file:"l3",ref:"PDF page 62"},
{id:"3m5",lec:"Lecture 3 · Descriptive Analysis",topic:"Correlation",diff:"Medium",type:"MCQ",q:"What is the possible range of the correlation coefficient?",opts:["0 to 100","−1 to +1","−∞ to +∞","0 to 1 only"],a:1,e:"Correlation is standardized and ranges from −1 to +1: −1 is perfect negative, 0 is no linear correlation, and +1 is perfect positive.",file:"l3",ref:"PDF page 64"},
{id:"3m6",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of position",diff:"Medium",type:"MCQ",q:"Which quartile is also the median?",opts:["Q1","Q2","Q3","IQR"],a:1,e:"Q2 is the 50th percentile and corresponds to the median.",file:"l3",ref:"PDF page 72"},
{id:"3m7",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of center",diff:"Medium",type:"True / False",q:"The median is generally less affected by extreme outliers than the mean.",opts:["True","False"],a:0,e:"The median depends on the middle position of ordered data, while an extreme value can pull the mean toward the tail.",file:"l3",ref:"PDF page 18"},
{id:"3m8",lec:"Lecture 3 · Descriptive Analysis",topic:"Variability",diff:"Medium",type:"True / False",q:"Measures of central tendency describe the center, while dispersion measures describe how spread out the data are.",opts:["True","False"],a:0,e:"The lecture explicitly distinguishes the center of data from its spread around that center.",file:"l3",ref:"PDF page 48"},
{id:"3h1",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of center",diff:"Hard",type:"MCQ",q:"A distribution is strongly right-skewed because of a very large value. Which relationship is generally expected?",opts:["Mean < median","Mean = median","Mean > median","Mode must be greater than mean"],a:2,e:"A large value in the right tail pulls the mean to the right. The lecture states that in a right-skewed distribution, the mean is generally larger than the median.",file:"l3",ref:"PDF page 20"},
{id:"3h2",lec:"Lecture 3 · Descriptive Analysis",topic:"Variability",diff:"Hard",type:"MCQ",q:"Two universities have the same mean score of 75. University A has standard deviation 10.8, while University B has 23.7. Which has more consistent results?",opts:["University A","University B","Both are equally consistent","The mean alone determines consistency"],a:0,e:"A smaller standard deviation indicates scores are more closely clustered around the mean. The lecture describes University A as more consistent.",file:"l3",ref:"PDF pages 30–32"},
{id:"3h3",lec:"Lecture 3 · Descriptive Analysis",topic:"Z-score and shape",diff:"Hard",type:"MCQ",q:"What does a Z-score measure?",opts:["The number of observations in a dataset","How many standard deviations a data point is from the mean","The difference between Q1 and Q3","The strength of a categorical association"],a:1,e:"A Z-score expresses a value's distance from the mean in standard-deviation units.",file:"l3",ref:"PDF page 53"},
{id:"3h4",lec:"Lecture 3 · Descriptive Analysis",topic:"Correlation",diff:"Hard",type:"MCQ",q:"Why is the correlation coefficient often preferred over covariance when comparing relationships measured in different units?",opts:["Correlation is unit-free and standardized","Covariance always equals zero","Correlation proves causation","Correlation can only be positive"],a:0,e:"Covariance depends on measurement units. Correlation standardizes the relationship and is dimensionless, allowing comparison across different units.",file:"l3",ref:"PDF pages 63–64"},
{id:"3h5",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of center",diff:"Hard",type:"True / False",q:"For an even number of observations, the median is the average of the two middle ordered values.",opts:["True","False"],a:0,e:"The slide explains that for even n, use the average of the values at positions n/2 and n/2 + 1.",file:"l3",ref:"PDF page 16"},
{id:"3h6",lec:"Lecture 3 · Descriptive Analysis",topic:"Variability",diff:"Hard",type:"True / False",q:"The range uses every observation in the dataset, so it is generally unaffected by extreme values.",opts:["True","False"],a:1,e:"Range uses only the minimum and maximum values, so an extreme observation can strongly change it.",file:"l3",ref:"PDF page 34"},
{id:"3h7",lec:"Lecture 3 · Descriptive Analysis",topic:"Covariance",diff:"Hard",type:"True / False",q:"A negative covariance indicates that the two variables tend to move in opposite directions.",opts:["True","False"],a:0,e:"When X increases, Y tends to decrease when covariance is negative.",file:"l3",ref:"PDF page 62"},
{id:"3h8",lec:"Lecture 3 · Descriptive Analysis",topic:"Measures of position",diff:"Hard",type:"True / False",q:"A measure of position describes where a value sits in relation to other values in a sample or population.",opts:["True","False"],a:0,e:"The lecture defines measures of position in terms of the position of one value relative to the other values; quartiles and percentiles are examples.",file:"l3",ref:"PDF page 72"}
];

const state={answers:{},wrong:{},xp:0,streak:0,done:0,mastered:0,session:[],index:0,section:"",started:0,timerId:null,secondsLeft:0,mode:"Study Mode",lastSummary:null};
const $=id=>document.getElementById(id);

function load(){
 try{
  const x=JSON.parse(localStorage.getItem("biTestBankV1")||"{}");
  Object.assign(state,{answers:x.answers||{},wrong:x.wrong||{},xp:x.xp||0,streak:x.streak||0,done:x.done||0,mastered:x.mastered||0});
 }catch(e){}
}
function save(){
 localStorage.setItem("biTestBankV1",JSON.stringify({answers:state.answers,wrong:state.wrong,xp:state.xp,streak:state.streak,done:state.done,mastered:state.mastered}));
}
function show(id){
 document.querySelectorAll(".view").forEach(v=>v.classList.remove("active"));
 $(id).classList.add("active");
 window.scrollTo({top:0,behavior:"smooth"});
}
function getWrong(){
 return Object.keys(state.wrong).map(id=>bank.find(q=>q.id===id)).filter(Boolean);
}
function setupQuestions(lec){
 const d=$("difficulty").value,t=$("qtype").value;
 return bank.filter(q=>(!lec||q.file===lec||q.lec===lec)&&(d==="All levels"||q.diff===d)&&(t==="All types"||q.type===t));
}

function renderDashboard(){
 $("totalDone").textContent=state.done;
 $("xp").textContent=state.xp;
 $("streak").textContent=state.streak;
 $("mastered").textContent=state.mastered;
 $("missed").textContent=getWrong().length;
 $("wrongCount").textContent=getWrong().length;

 const attempted=Object.keys(state.answers).length;
 const correct=Object.values(state.answers).filter(a=>a.correct).length;
 $("accuracy").textContent=attempted?Math.round(correct/attempted*100)+"%":"—";

 const pct=Math.round(attempted/bank.length*100);
 $("progressText").textContent=pct+"%";
 $("progressBar").style.width=pct+"%";

 const badges=[
  ["First steps",state.done>=1],
  ["10 answered",state.done>=10],
  ["Sharp thinker",attempted>=10&&correct/attempted>=.8],
  ["Mistake hunter",state.mastered>=5],
  ["XP 100",state.xp>=100],
  ["Course explorer",new Set(Object.values(state.answers).map(a=>a.lec)).size>=3]
 ];
 $("badges").innerHTML=badges.map(([n,on])=>`<span class="badge ${on?"unlocked":""}">${on?"🏅":"🔒"} ${n}</span>`).join("");

 const lectures=[
  ["Lecture 1 · Introduction to BI","BI foundations, DIKW, analytics, lifecycle, OLTP / OLAP and data warehouses","l1"],
  ["Lecture 2 · Data Preprocessing","EDA, data quality, missing values, outliers, integration and transformation","l2"],
  ["Lecture 3 · Descriptive Analysis","Mean, median, mode, variability, position, covariance and correlation","l3"]
 ];
 $("lectureCards").innerHTML=lectures.map(([name,desc,key])=>{
  let n=bank.filter(q=>q.file===key).length;
  return `<article class="lecture">
   <span class="tag">${key==="l1"?"Chapter 01":key==="l2"?"Chapter 02 · Part 01":"Chapter 02 · Part 02"}</span>
   <h3>${name}</h3><p>${desc}</p>
   <div class="lecture-foot">
    <span>${n} questions · ${bank.filter(q=>q.file===key&&q.diff==="Medium").length} medium / ${bank.filter(q=>q.file===key&&q.diff==="Hard").length} hard</span>
    <button class="btn primary small" onclick="startQuiz('${key}')">Start →</button>
   </div>
  </article>`;
 }).join("");
}

function startQuiz(lec,onlyWrong=false){
 clearInterval(state.timerId);
 let list=onlyWrong?getWrong():setupQuestions(lec);
 if(!list.length){
  alert(onlyWrong?"No incorrect questions to retry yet.":"No questions match these filters. Try another difficulty or type.");
  return;
 }
 state.session=list.slice().sort(()=>Math.random()-.5);
 state.index=0;
 state.section=lec||"Full course practice";
 state.started=Date.now();
 state.mode=$("mode").value;
 state.secondsLeft=Number($("duration").value)*60;

 $("timer").classList.toggle("hidden",state.mode!=="Exam Mode");
 if(state.mode==="Exam Mode"){
  updateTimer();
  state.timerId=setInterval(()=>{
   state.secondsLeft--;
   updateTimer();
   if(state.secondsLeft<=0){
    clearInterval(state.timerId);
    finishQuiz(true);
   }
  },1000);
 }
 $("quitQuiz").textContent="Exit quiz";
 show("quizView");
 renderQuestion();
}

function updateTimer(){
 let m=Math.floor(state.secondsLeft/60),s=state.secondsLeft%60;
 $("timer").textContent=`${m}:${String(s).padStart(2,"0")}`;
 $("timer").style.color=state.secondsLeft<60?"#ff8c95":"var(--gold)";
}

function renderQuestion(){
 const q=state.session[state.index];
 $("quizCrumb").textContent=state.section+" · "+state.mode;
 $("qCount").textContent=`Question ${state.index+1} of ${state.session.length}`;
 $("quizProgress").style.width=(state.index/state.session.length*100)+"%";
 $("qMeta").innerHTML=`<span class="pill">${q.topic}</span><span class="pill level">${q.diff}</span><span class="pill">${q.type}</span>`;
 $("questionText").textContent=q.q;
 $("answers").innerHTML="";
 $("feedback").className="feedback";
 $("feedback").innerHTML="";
 $("nextQuestion").disabled=true;

 q.opts.forEach((opt,i)=>{
  let b=document.createElement("button");
  b.className="answer";
  b.innerHTML=`<span class="letter">${q.type==="True / False"?(i===0?"T":"F"):String.fromCharCode(65+i)}</span><span>${opt}</span>`;
  b.onclick=()=>selectAnswer(i);
  $("answers").appendChild(b);
 });
}

function selectAnswer(i){
 const q=state.session[state.index];
 if($("nextQuestion").disabled===false)return;

 const correct=i===q.a;
 const previous=state.answers[q.id];

 if(!previous){
  state.done++;
  state.xp+=correct?10:2;
  state.streak=correct?state.streak+1:0;
  if(correct)state.mastered++;
 }else if(!previous.correct&&correct){
  state.xp+=8;
  state.mastered++;
 }

 state.answers[q.id]={correct,choice:i,lec:q.lec};
 if(!correct)state.wrong[q.id]={choice:i};
 else delete state.wrong[q.id];

 save();
 renderDashboard();

 [...$("answers").children].forEach((b,j)=>{
  b.disabled=true;
  if(j===q.a)b.classList.add("correct");
  if(j===i&&!correct)b.classList.add("wrong");
 });

 const f=$("feedback");
 f.className="feedback show "+(correct?"good":"bad");
 f.innerHTML=`
  <h3>${correct?"✓ Correct answer":"✕ Not quite — review this one"}</h3>
  <p><b>Correct answer:</b> ${q.opts[q.a]}</p>
  ${!correct?`<p><b>Your answer:</b> ${q.opts[i]}</p>`:""}
  <p>${q.e}</p>
  <p class="citation">SOURCE: ${FILES[q.file]} · ${q.ref}</p>`;

 $("nextQuestion").disabled=false;
 $("nextQuestion").textContent=state.index===state.session.length-1?"Finish section →":"Next question →";
 $("quizProgress").style.width=((state.index+1)/state.session.length*100)+"%";
}

function nextQuestion(){
 if(state.index<state.session.length-1){
  state.index++;
  renderQuestion();
 }else finishQuiz(false);
}

function finishQuiz(timeUp){
 clearInterval(state.timerId);
 const list=state.session;
 let right=0,wrong=0;

 list.forEach(q=>{
  const a=state.answers[q.id];
  if(a?.correct)right++;
  else if(a)wrong++;
 });

 const pct=Math.round(right/list.length*100);
 const elapsed=Math.floor((Date.now()-state.started)/1000);
 const time=state.mode==="Exam Mode"&&timeUp?"Time expired":fmtTime(elapsed);
 let badge=pct>=90?"BI Master":pct>=75?"Data Analyst":pct>=50?"Progressing Analyst":"Keep Practicing";

 state.lastSummary={list,lec:state.section,pct,right,wrong,time};

 $("summaryTitle").textContent=state.section+" complete";
 $("summaryMessage").textContent=timeUp
  ?"The countdown ended. Review the questions you missed and try again."
  :pct>=75
  ?"Great work. Review any missed questions to strengthen your understanding."
  :"Keep going. Use the explanations and revision report to improve your next attempt.";

 $("masteryBadge").textContent="🏅 "+badge;
 $("sumScore").textContent=pct+"%";
 $("sumCorrect").textContent=right+" / "+list.length;
 $("sumWrong").textContent=wrong;
 $("sumTime").textContent=time;
 $("sumAccuracy").textContent=pct+"%";
 $("sumBar").style.width=pct+"%";

 $("summaryMistakes").disabled=wrong===0;
 $("summaryMistakes").style.opacity=wrong===0?".45":"1";
 show("summaryView");
 renderDashboard();
}

function fmtTime(s){
 return Math.floor(s/60)+":"+String(s%60).padStart(2,"0");
}

function renderReport(){
 const misses=getWrong();

 $("reportSummary").innerHTML=`
  <div class="stat"><strong>${misses.length}</strong><span>Questions to revise</span></div>
  <div class="stat"><strong>${Object.keys(state.answers).length}</strong><span>Answered</span></div>
  <div class="stat"><strong>${state.mastered}</strong><span>Correct on first / retry</span></div>`;

 if(!misses.length){
  $("reportItems").innerHTML='<div class="empty">🎉 No incorrect answers saved. Complete a quiz and your missed questions will appear here.</div>';
  $("retryWrong").disabled=true;
 }else{
  $("retryWrong").disabled=false;
  $("reportItems").innerHTML=misses.map(q=>{
   let choice=state.wrong[q.id]?.choice;
   return `<article class="mistake">
    <div class="q-meta">
     <span class="pill">${q.lec}</span>
     <span class="pill level">${q.diff}</span>
     <span class="pill">${q.topic}</span>
    </div>
    <h3>${q.q}</h3>
    <p class="wrong-choice"><b>Your answer:</b> ${q.opts[choice]}</p>
    <p class="right-choice"><b>Correct answer:</b> ${q.opts[q.a]}</p>
    <p><b>Explanation:</b> ${q.e}</p>
    <p class="citation">SOURCE: ${FILES[q.file]} · ${q.ref}</p>
   </article>`;
  }).join("");
 }
}

$("allQuiz").onclick=()=>startQuiz(null);
$("homeBtn").onclick=()=>{renderDashboard();show("dashboard")};
$("reportBtn").onclick=()=>{renderReport();show("reportView")};
$("reportHome").onclick=()=>show("dashboard");
$("nextQuestion").onclick=nextQuestion;

$("quitQuiz").onclick=()=>{
 if(confirm("Exit this quiz? Answers already given will be saved.")){
  clearInterval(state.timerId);
  renderDashboard();
  show("dashboard");
 }
};

$("summaryHome").onclick=()=>{renderDashboard();show("dashboard")};

$("summaryRetry").onclick=()=>{
 let lec=state.lastSummary?.lec;
 let key=Object.keys(FILES).find(k=>FILES[k]&&bank.some(q=>q.file===k&&q.lec===lec));
 if(lec==="Full course practice")key=null;
 startQuiz(key);
};

$("summaryMistakes").onclick=()=>startQuiz(null,true);
$("retryWrong").onclick=()=>startQuiz(null,true);

$("clearProgress").onclick=()=>{
 if(confirm("Delete all saved answers, XP, streak and revision mistakes?")){
  localStorage.removeItem("biTestBankV1");
  Object.assign(state,{answers:{},wrong:{},xp:0,streak:0,done:0,mastered:0});
  renderDashboard();
  renderReport();
 }
};

load();
renderDashboard();
</script>
</body>
</html>
