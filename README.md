<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Student Request Letter</title>
<style>
*{box-sizing:border-box}
body{
 margin:0; min-height:100vh; padding:28px 16px;
 display:flex; align-items:center; justify-content:center;
 font-family:Arial,Helvetica,sans-serif; color:#183322;
 background:linear-gradient(135deg,#d8f8df 0%,#8be39b 52%,#20a94b 100%);
}
.container{
 width:100%; max-width:650px; padding:30px;
 background:#fff; border-radius:20px;
 box-shadow:0 16px 40px rgba(18,105,48,.20);
 animation:float 4s ease-in-out infinite;
}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
header{text-align:center;margin-bottom:24px}
h1{margin:0 0 8px;color:#15803d;font-size:30px}
.college-title{margin:0;color:#287344;font-size:15px;font-weight:bold;letter-spacing:.35px}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.field{display:flex;flex-direction:column;gap:7px;min-width:0}
.full{grid-column:1/-1}
label{font-weight:700;font-size:14px;color:#245b36}
input,select,textarea{
 width:100%;padding:12px 13px;border:1px solid #c9dfcf;
 border-radius:10px;font:14px Arial,sans-serif;color:#203629;background:#fff;
 outline:none;transition:border-color .2s,box-shadow .2s;
}
input:focus,select:focus,textarea:focus{border-color:#20a94b;box-shadow:0 0 0 3px rgba(32,169,75,.12)}
input[readonly],textarea[readonly]{background:#effaf1;color:#356345}
.phone-wrap{display:flex;align-items:center;border:1px solid #c9dfcf;border-radius:10px;overflow:hidden}
.phone-wrap:focus-within{border-color:#20a94b;box-shadow:0 0 0 3px rgba(32,169,75,.12)}
.prefix{padding:12px 10px;background:#effaf1;color:#287344;font-weight:bold;border-right:1px solid #c9dfcf}
.phone-wrap input{border:0;border-radius:0;box-shadow:none!important}
textarea{min-height:150px;resize:vertical;line-height:1.5}
button{
 width:100%;margin-top:22px;padding:15px 18px;border:0;border-radius:12px;
 color:#fff;font-size:16px;font-weight:bold;cursor:pointer;
 background:linear-gradient(135deg,#20a94b,#15803d);
 box-shadow:0 8px 18px rgba(21,128,61,.25);
 transition:transform .2s,box-shadow .2s;
}
button:hover{transform:translateY(-3px);box-shadow:0 12px 22px rgba(21,128,61,.32)}
button:active{transform:translateY(-1px)}
#generated{display:none;margin-top:24px;padding:20px;border:1px solid #b9e4c3;border-radius:14px;background:
#f5fff7}
#generated h2{margin:0 0 12px;color:#15803d;font-size:19px}
#letter{white-space:pre-line;line-height:1.65;font-size:14px;color:#203629;overflow-wrap:anywhere}
.note{font-size:12px;color:#66816d;margin:0}
@media(max-width:600px){
 body{padding:14px 10px;align-items:flex-start}
 .container{padding:20px 16px;border-radius:16px;margin:8px 0}
 h1{font-size:24px}.college-title{font-size:13px}
 .form-grid{grid-template-columns:1fr;gap:14px}
 .full{grid-column:auto}
 input,select,textarea,button{font-size:15px}
}
</style>
</head>
<body>
<main class="container">
 <header>
 <h1>Student Request Letter</h1>
 <p class="college-title">NARAYANA ENGINEERING COLLEGE, NELLORE</p>
 </header>
 <form id="requestForm">
 <div class="form-grid">
 <div class="field">
 <label for="date">Date</label>
 <input type="date" id="date" required>
 </div>
 <div class="field">
 <label for="phone">Receiver WhatsApp Number</label>
 <div class="phone-wrap">
 <span class="prefix">+91</span>
 <input type="tel" id="phone" inputmode="numeric" maxlength="10"
 pattern="[6-9][0-9]{9}" placeholder="10-digit mobile number"
 aria-label="10-digit Indian mobile number" required>
 </div>
 </div>
 <div class="field full">
 <label for="recipient">To</label>
 <input type="text" id="recipient" placeholder="e.g. The Head of the Department" required>
 </div>
 <div class="field full"
 <label for="college">College</label>
 <input type="text" id="college" value="NARAYANA ENGINEERING COLLEGE, NELLORE" readonly>
 </div>
 <div class="field">
 <label for="salutation">Respected</label>
 <select id="salutation" required>
 <option value="">-- Select --</option>
 <option>Respected Sir,</option>
 <option>Respected Madam,</option>
 <option>Respected Sir/Madam,</option>
 </select>
 </div>
 <div class="field">
 <label for="studentName">Student Name</label>
 <input type="text" id="studentName" placeholder="Enter your name" required>
 </div>
 <div class="field">
 <label for="rollNumber">Roll Number</label>
 <input type="text" id="rollNumber" placeholder="Enter your roll number" required>
 </div>
 <div class="field">
 <label for="branch">Branch</label>
 <select id="branch" required>
 <option value="">-- Select Branch --</option>
 <option value="CSE">CSE - Computer Science and Engineering</option>
 <option value="CSE (AI&DS)">CSE (AI&DS) - Computer Science and Engineering (Artificial Intelligence and 
Data Science)</option>
 <option value="CSE (AI&ML)">CSE (AI&ML) - Computer Science and Engineering (Artificial Intelligence and 
Machine Learning)</option>
 <option value="CSE (AI)">CSE (AI) - Computer Science and Engineering (Artificial Intelligence)</option>
 <option value="ECE">ECE - Electronics and Communication Engineering</option>
 <option value="EEE">EEE - Electrical and Electronics Engineering</option>
 <option value="MECH">MECH - Mechanical Engineering</option>
 <option value="CIVIL">CIVIL - Civil Engineering</option>
 </select>
 </div>
 <div class="field">
 <label for="section">Section</label>
 <select id="section" required>
 <option value="">-- Select Section --</option>
 <option>A</option><option>B</option><option>C</option>
 <option>D</option><option>E</option><option>F</option>
 </select>
 </div>
 <div class="field full">
 <label for="reason">Enter Reason</label>
 <input type="text" id="reason" placeholder="Type reason e.g. fever, stomach pain, village..." required>
 </div>
 <div class="field full">
 <label for="subject">Subject</label>
 <input type="text" id="subject" readonly placeholder="Subject will be generated automatically">
 </div>
 <div class="field full">
 <label for="bodyText">Body of the Letter</label>
 <textarea id="bodyText" readonly placeholder="Letter body will be generated automatically"></textarea>
 </div>
 <div class="field full">
 <label for="signature">Person Signature</label>
 <input type="text" id="signature" placeholder="Enter your name as signature" required>
 </div>
 </div>
 <button type="submit">Generate Letter &amp; Send on WhatsApp</button>
 </form>
 <section id="generated" aria-live="polite">
 <h2>Generated Letter</h2>
 <div id="letter"></div>
 </section>
</main>
<script>
"use strict";
const form = document.getElementById("requestForm");
const dateInput = document.getElementById("date");
const phoneInput = document.getElementById("phone");
const recipientInput = document.getElementById("recipient");
const salutationInput = document.getElementById("salutation");
const nameInput = document.getElementById("studentName");
const rollInput = document.getElementById("rollNumber");
const branchInput = document.getElementById("branch");
const sectionInput = document.getElementById("section");
const reasonInput = document.getElementById("reason");
const subjectInput = document.getElementById("subject");
const bodyInput = document.getElementById("bodyText");
const signatureInput = document.getElementById("signature");
const generatedBox = document.getElementById("generated");
const letterOutput = document.getElementById("letter");
function classifyReason(reason) 
const value = reason.trim().toLowerCase();
 if (!value) return "other";
 if (value.includes("stomach") || value.includes("pain")) return "stomach";
 if (value.includes("fever") || value.includes("sick") || value.includes("health")) return "fever";
 if (value.includes("village") || value.includes("home")) return "village";
 if (value.includes("accident")) return "accident";
 return "other";
}
function getSubject(reason, type) {
 const subjects = {
 fever: "Request for Leave Due to Fever",
 stomach: "Request for Leave Due to Stomach Pain",
 village: "Request for Leave to Visit Village",
 accident: "Request for Leave Due to Accident"
 };
 if (subjects[type]) return subjects[type];
 const cleanReason = reason.trim();
 if (!cleanReason) return "";
 return "Request Regarding " + cleanReason.charAt(0).toUpperCase() + cleanReason.slice(1);
}
function getBody(type, name, roll, branch, section, reason) {
 const intro = `I am ${name}, Roll No: ${roll}, studying in the ${branch} branch, Section ${section}.`;
 const endings = " Therefore, I kindly request you to grant me leave for the required period. I shall be grateful 
for your kind consideration.";
 switch (type) {
 case "fever":
 return intro + " I am suffering from fever and I am unable to attend college." + endings;
 case "stomach":
 return intro + " I am suffering from stomach pain and I am unable to attend college." + endings;
 case "village":
 return intro + " I need to visit my village due to personal reasons." + endings;
 case "accident":
 return intro + " Due to an unexpected accident, I am unable to attend college." + endings;
 default:
 return intro + ` I am writing this letter regarding ${reason.trim()}. Therefore, I kindly request you to 
consider my request and grant me the necessary permission. I shall be grateful for your kind consideration.`;
 }
}
function updateLetterPreview() {
 const reason = reasonInput.value;
 const type = classifyReason(reason);
 const branchOption = branchInput.options[branchInput.selectedIndex];
 const branch = branchInput.value ? branchInput.value : "[Branch]";
 const name = nameInput.value.trim() || "[Name]";
 const roll = rollInput.value.trim() || "[Roll Number]";
 const section = sectionInput.value || "[Section]";
 subjectInput.value = getSubject(reason, type);
 bodyInput.value = reason.trim()
 ? getBody(type, name, roll, branch, section, reason)
 : "";
}
reasonInput.addEventListener("input", updateLetterPreview);
nameInput.addEventListener("input", updateLetterPreview);
rollInput.addEventListener("input", updateLetterPreview);
branchInput.addEventListener("change", updateLetterPreview);
sectionInput.addEventListener("change", updateLetterPreview);
phoneInput.addEventListener("input", () => {
 phoneInput.value = phoneInput.value.replace(/\\D/g, "").slice(0, 10);
});
form.addEventListener("submit", function(event) {
 event.preventDefault();
 const phone = phoneInput.value.trim();
 if (!/^[6-9][0-9]{9}$/.test(phone)) {
 alert("Please enter a valid 10-digit Indian mobile number.");
 phoneInput.focus();
 return;
 }
 if (!form.reportValidity()) return;
 updateLetterPreview();
 const selectedDate = new Date(dateInput.value + "T00:00:00");
 const formattedDate = selectedDate.toLocaleDateString("en-IN");
 const message = `Date: ${formattedDate}
To,
${recipientInput.value.trim()}
NARAYANA ENGINEERING COLLEGE, NELLORE
${salutationInput.value}
Subject: ${subjectInput.value}
${bodyInput.value}
Thank you
Yours faithfully,
${signatureInput.value.trim()}`;
 letterOutput.textContent = message;
 generatedBox.style.display = "block";
 const whatsappURL = "https://wa.me/91" + phone + "?text=" + encodeURIComponent(message);
 const whatsappWindow = window.open(whatsappURL, "_blank");
 if (!whatsappWindow) {
 alert("Your letter is ready, but the browser blocked the WhatsApp tab. Please allow pop-ups and submit again.
");
 }
});
updateLetterPreview();
</script>
</body>
</html
 
