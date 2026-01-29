# Ashu-phetology-lab<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ashu Phetology Lab Centre</title>
  <style>
    body { font-family: Arial, sans-serif; margin:0; background:#f4f8fb; }
    header { background:#0a6ebd; color:#fff; padding:20px; text-align:center; }
    section { padding:30px; margin:20px; background:#fff; border-radius:10px; box-shadow:0 0 10px rgba(0,0,0,0.1); }
    h2 { color:#0a6ebd; }
    footer { background:#0a6ebd; color:#fff; text-align:center; padding:15px; }
    ul { line-height:1.8; }
  </style>
</head>
<body><header>
  <h1>🔬 Ashu Phetology Lab Centre</h1>
  <p>Trusted Diagnostic & Pathology Services</p>
</header><section>
  <h2>About Us</h2>
  <p>
    Ashu Phetology Lab Centre provides accurate, reliable, and timely diagnostic services.
    We use modern equipment and maintain strict quality standards to ensure the best
    patient care.
  </p>
</section><section>
  <h2>🧪 Blood Tests with Prices</h2>
  <ul>
    <li>CBC – ₹250</li>
    <li>Hemoglobin – ₹120</li>
    <li>ESR – ₹100</li>
    <li>Blood Group – ₹150</li>
    <li>Blood Sugar (F/PP/R) – ₹100</li>
    <li>HbA1c – ₹450</li>
    <li>Lipid Profile – ₹700</li>
    <li>LFT – ₹650</li>
    <li>KFT – ₹650</li>
    <li>Thyroid Profile – ₹500</li>
    <li>Urine Routine – ₹150</li>
    <li>Dengue (NS1/IgG/IgM) – ₹700</li>
    <li>Malaria – ₹200</li>
    <li>HIV – ₹400</li>
    <li>HBsAg – ₹350</li>
    <li>Vitamin D – ₹900</li>
    <li>Vitamin B12 – ₹600</li>
  </ul>
</section><section>
  <h2>💰 Discount Test Packages (10% OFF)</h2>
  <ul>
    <li><strong>Basic Health Package</strong><br>
        Actual Price: <del>₹1110</del> <br>
        <b>Offer Price: ₹999 (10% OFF)</b><br>
        (CBC, ESR, Blood Sugar, Urine)
    </li>
    <br>
    <li><strong>Diabetes Care Package</strong><br>
        Actual Price: <del>₹1440</del> <br>
        <b>Offer Price: ₹1299 (10% OFF)</b><br>
        (Fasting Sugar, PP Sugar, HbA1c)
    </li>
    <br>
    <li><strong>Full Body Checkup</strong><br>
        Actual Price: <del>₹2220</del> <br>
        <b>Offer Price: ₹1999 (10% OFF)</b><br>
        (CBC, LFT, KFT, Lipid, Thyroid, Sugar, Urine)
    </li>
    <br>
    <li><strong>Senior Citizen Package</strong><br>
        Actual Price: <del>₹1660</del> <br>
        <b>Offer Price: ₹1499 (10% OFF)</b><br>
        (CBC, Sugar, Lipid, KFT)
    </li>
  </ul>
  <p style="color:green; font-weight:bold;">🎉 Flat 10% Discount on All Packages – Limited Time Offer</p>
</section><section>
  <h2>📅 Online Test Booking</h2>
  <form onsubmit="sendWhatsApp(); return false;">
    <input type="text" id="name" placeholder="Patient Name" required style="width:100%; padding:8px; margin:5px 0;">
    <input type="text" id="phone" placeholder="Phone Number" required style="width:100%; padding:8px; margin:5px 0;">
    <input type="text" id="test" placeholder="Test Name" required style="width:100%; padding:8px; margin:5px 0;">
    <input type="date" id="date" required style="width:100%; padding:8px; margin:5px 0;">
    <button type="submit" style="padding:10px; background:#0a6ebd; color:#fff; border:none; width:100%;">Book Test & Send WhatsApp</button>
  </form>
</section><section>
  <h2>Contact Details</h2>
  <p><strong>📞 Phone:</strong> 9045478330</p>
  <p><strong>📍 Address:</strong><br>
     Main Market, Village Ramgarh<br>
     Chandigarh Road, Ludhiana<br>
     Punjab, India
  </p>
  <p><strong>🏢 Head Office:</strong><br>
     Bharat Clinical Lab
  </p>
  <p>
    <a href="https://wa.me/919045478330" target="_blank" style="color:green; font-weight:bold;">💬 Chat on WhatsApp</a>
  </p>
</section><section>
  <h2>🤖 Smart AI Lab Assistant</h2>
  <p>AI will guide customers about tests, prices, packages, discounts & booking.</p>
  <div style="border:1px solid #0a6ebd; padding:15px; border-radius:10px; max-width:420px;">
    <div id="chat" style="height:180px; overflow-y:auto; background:#f9f9f9; padding:10px; margin-bottom:10px;"></div>
    <input type="text" id="userInput" placeholder="Ask about test, price, package, discount..." style="width:70%; padding:8px;">
    <button onclick="sendMsg()" style="padding:8px; background:#0a6ebd; color:#fff; border:none;">Send</button>
  </div>
</section><script>
function sendMsg(){
  const input = document.getElementById('userInput');
  const chat = document.getElementById('chat');
  if(input.value.trim()==='') return;

  const userMsg = input.value.toLowerCase();
  chat.innerHTML += '<p><b>You:</b> '+input.value+'</p>';

  let reply = 'Please type test name, price, package, discount or booking.';

  if(userMsg.includes('cbc')) reply = 'CBC test price is ₹250.';
  else if(userMsg.includes('thyroid')) reply = 'Thyroid profile price is ₹500.';
  else if(userMsg.includes('vitamin d')) reply = 'Vitamin D test price is ₹900.';
  else if(userMsg.includes('package')) reply = 'We have Basic, Diabetes, Full Body & Senior Citizen packages with 10% OFF.';
  else if(userMsg.includes('full body')) reply = 'Full Body Checkup: ₹1999 after 10% discount.';
  else if(userMsg.includes('diabetes')) reply = 'Diabetes Care Package: ₹1299 after 10% discount.';
  else if(userMsg.includes('discount')) reply = 'Flat 10% OFF on all health packages.';
  else if(userMsg.includes('book') || userMsg.includes('booking')) reply = 'To book a test, please fill the booking form above. Booking goes directly to WhatsApp.';
  else if(userMsg.includes('time')) reply = 'Lab timing: 8 AM to 8 PM.';
  else if(userMsg.includes('address')) reply = 'Main Market, Village Ramgarh, Chandigarh Road, Ludhiana.';
  else if(userMsg.includes('phone')) reply = 'You can call us at 9045478330.';

  setTimeout(()=>{
    chat.innerHTML += '<p><b>AI:</b> '+reply+'</p>';
    chat.scrollTop = chat.scrollHeight;
  },400);

  input.value='';
}
}
}

function sendWhatsApp(){
  const name = document.getElementById('name').value;
  const phone = document.getElementById('phone').value;
  const test = document.getElementById('test').value;
  const date = document.getElementById('date').value;

  const msg = `New Test Booking%0AName: ${name}%0APhone: ${phone}%0ATest: ${test}%0ADate: ${date}`;
  window.open(`https://wa.me/919045478330?text=${msg}`, '_blank');
}
</script><footer>
  <p>© 2026 Ashu Phetology Lab Centre | All Rights Reserved</p>
</footer></body>
</html>
