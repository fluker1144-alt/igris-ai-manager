# igris-ai-manager

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>IGRIS | AI Film Studio</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090a0d;color:#eee;font-family:Arial,sans-serif}
header{padding:24px;background:#111318;border-bottom:1px solid #86202b}
header h1{color:#e32942;font-size:34px;margin:0}
header p{color:#aaa;margin-bottom:0}
main{max-width:850px;margin:auto;padding:16px}
.card{background:#15171d;border:1px solid #30313a;border-radius:14px;padding:18px;margin:16px 0}
h2{font-size:19px;margin-top:0;color:#f2f2f2}
label{display:block;margin-top:14px;color:#bbb;font-size:13px}
input,select,textarea{width:100%;padding:13px;margin-top:7px;background:#22252d;color:white;border:1px solid #41434d;border-radius:8px;font-size:15px}
textarea{min-height:85px}
button{width:100%;padding:14px;border:0;border-radius:8px;background:#b51d32;color:white;font-size:15px;font-weight:bold;margin-top:13px}
button.secondary{background:#30333d}
small,.muted{color:#999}
.status{color:#4bdb9b}
.output{white-space:pre-wrap;line-height:1.6;color:#ddd;font-size:14px}
.stat{display:inline-block;background:#22252d;padding:10px;border-radius:8px;margin:4px}
</style>
</head>
<body>
<header>
<h1>IGRIS</h1>
<p>UNIVERSAL AI CINEMATIC FILM STUDIO</p>
<p class="status">● Studio dashboard online</p>
</header>
<main>
<div class="card">
<h2>Studio Overview</h2>
<div class="stat">🎬 Film Production</div>
<div class="stat">🌍 Hindi + English</div>
<div class="stat">⚡ Free-first</div>
<p class="muted">Create original cinematic movie projects across every genre.</p>
</div>

<div class="card">
<h2>01 — Create Your Movie</h2>
<label>Movie title</label>
<input id="title" placeholder="Enter your movie title">
<label>Genre</label>
<select id="genre">
<option>Action</option>
<option>Crime and Mafia</option>
<option>Thriller</option>
<option>Horror</option>
<option>Science Fiction</option>
<option>Fantasy</option>
<option>Superhero</option>
<option>Mystery</option>
<option>Romance</option>
<option>Drama</option>
<option>Adventure</option>
<option>Historical Fiction</option>
</select>
<label>Movie format</label>
<select id="format">
<option>AI decides</option>
<option>Shorts — 30 to 60 seconds</option>
<option>Short Film — 5 to 15 minutes</option>
<option>Feature Film — 60 to 120 minutes</option>
</select>
<label>Language</label>
<select id="language">
<option>Hindi and English</option>
<option>Hindi</option>
<option>English</option>
</select>
<label>Visual style</label>
<select id="style">
<option>Photorealistic Hollywood cinema</option>
<option>Dark cinematic realism</option>
<option>Epic cinematic realism</option>
<option>Documentary realism</option>
</select>
<label>Story idea</label>
<textarea id="idea" placeholder="Describe your movie idea. Leave blank for an original concept brief."></textarea>
<label>Main characters</label>
<textarea id="characters" placeholder="Optional: characters, names and personalities"></textarea>
<button onclick="createProject()">CREATE MOVIE PROJECT</button>
</div>

<div class="card">
<h2>02 — Screenplay Studio</h2>
<p class="muted">Generate a production brief to use with an AI writing model.</p>
<div id="output" class="output">Your movie project will appear here.</div>
<button class="secondary" onclick="copyOutput()">COPY PROJECT BRIEF</button>
<button class="secondary" onclick="downloadOutput()">DOWNLOAD PROJECT</button>
</div>

<div class="card">
<h2>03 — Production Pipeline</h2>
<p>1. Original story and screenplay</p>
<p>2. Character and location design</p>
<p>3. Scene-by-scene direction</p>
<p>4. Cinematic video generation</p>
<p>5. Voice acting and dialogue</p>
<p>6. Soundtrack and sound effects</p>
<p>7. Editing and colour grading</p>
<p>8. Trailer, poster and final film</p>
<p class="muted">Production integrations will be connected in subsequent development stages.</p>
</div>

<div class="card">
<h2>04 — YouTube Publishing</h2>
<p class="status">● Manual approval policy</p>
<p>Public uploads require your approval.</p>
<p class="muted">YouTube account connection and upload automation are not yet implemented.</p>
</div>

<div class="card">
<h2>05 — System Settings</h2>
<p>Mode: Free-first</p>
<p>Autonomous planning: Enabled</p>
<p>Automatic public publishing: Disabled</p>
<p>Purchases and subscriptions: Approval required</p>
</div>
</main>
<script>
let project="";
function createProject(){
const title=document.getElementById("title").value.trim()||"Untitled Original Film";
const genre=document.getElementById("genre").value;
const format=document.getElementById("format").value;
const language=document.getElementById("language").value;
const style=document.getElementById("style").value;
const idea=document.getElementById("idea").value.trim()||"Develop a completely original story in this genre.";
const characters=document.getElementById("characters").value.trim()||"Create original characters with distinct personalities and motivations.";
project=`IGRIS — ORIGINAL FILM PRODUCTION BRIEF

TITLE: ${title}
GENRE: ${genre}
FORMAT: ${format}
LANGUAGE: ${language}
VISUAL STYLE: ${style}

STORY CONCEPT:
${idea}

CHARACTERS:
${characters}

DIRECTOR INSTRUCTIONS:
Create an original professional cinematic film.
Write a complete screenplay with natural dialogue.
Develop believable characters and emotional arcs.
Create a scene-by-scene breakdown.
Specify camera angles, lighting and cinematography.
Maintain character and location continuity.
Include realistic performances and sound design.
Create a production plan for every scene.
Use original material and copyright-safe assets.

PRODUCTION REQUIREMENTS:
1. Logline and synopsis.
2. Full screenplay.
3. Character biographies.
4. Scene breakdown.
5. Visual direction.
6. Dialogue and narration.
7. Sound and music plan.
8. Editing and post-production plan.
9. Poster and trailer concepts.

IMPORTANT:
This is a production brief, not a generated video.
Connect an actual AI model to generate the screenplay and
video-generation services to produce the finished film.
`;
document.getElementById("output").textContent=project;
}
function copyOutput(){
if(!project){alert("Create a movie project first.");return;}
navigator.clipboard.writeText(project).then(()=>alert("Project brief copied."));
}
function downloadOutput(){
if(!project){alert("Create a movie project first.");return;}
const blob=new Blob([project],{type:"text/plain"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;a.download="IGRIS_Movie_Project.txt";a.click();
URL.revokeObjectURL(url);
}
</script>
</body>
</html>
