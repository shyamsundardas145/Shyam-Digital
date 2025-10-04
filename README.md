# Shyam-Digital
A simple registration form for Shyam Digital.
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Shyam Digital — Registration</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f6f8fb; margin:0; padding:20px; }
    .container { max-width:720px; margin:30px auto; background:#fff; border-radius:12px; padding:22px; box-shadow:0 6px 20px rgba(25,25,50,0.06); }
    h1 { margin:0 0 8px; font-size:22px; color:#0f1724; }
    p.sub { margin:0 0 18px; color:#475569; }
    label { display:block; margin:12px 0 6px; font-weight:600; color:#334155; }
    input[type="text"], textarea, input[type="tel"] {
      width:100%; padding:10px 12px; border:1px solid #e6e9ef; border-radius:8px; font-size:15px;
    }
    textarea { min-height:100px; resize:vertical; }
    button { margin-top:16px; background:#0b69ff; color:white; padding:12px 16px; border:0; border-radius:10px; cursor:pointer; font-weight:700; }
    .small { font-size:13px; color:#64748b; margin-top:8px; }
    .hidden { display:none; }
    .success { background:#ecfdf5; color:#065f46; border:1px solid #bbf7d0; padding:10px 12px; border-radius:8px; }
    .footer { text-align:center; font-size:13px; color:#94a3b8; margin-top:16px; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Shyam Digital — Registration Form</h1>
    <p class="sub">Please fill this registration. After submit you'll see a confirmation message.</p>

    <!--
      IMPORTANT:
      Replace action URL below with your Formspree endpoint.
      Example: action="https://formspree.io/f/yourFormId"
    -->
    <form id="regForm" method="POST" action="https://formspree.io/f/yourFormId">
      <label for="regnum">Registration Number *</label>
      <input id="regnum" name="Registration Number" type="text" required placeholder="Enter registration number">

      <label for="name">Your Name *</label>
      <input id="name" name="Your Name" type="text" required placeholder="Full name">

      <label for="father">Father's Name *</label>
      <input id="father" name="Father's Name" type="text" required placeholder="Father's full name">

      <label for="address">Full Address *</label>
      <textarea id="address" name="Full Address" required placeholder="Full postal address"></textarea>

      <label for="phone">Phone Number *</label>
      <input id="phone" name="Phone Number" type="tel" required pattern="[0-9]{6,15}" placeholder="Digits only (6-15 digits)">

      <!-- Hidden field to help identify form source in email -->
      <input type="hidden" name="_subject" value="New registration — Shyam Digital">
      <input type="hidden" name="_language" value="en">

      <button type="submit">Submit Registration</button>
    </form>

    <div id="thanks" class="success hidden" role="status">
      Thank you! Your registration has been submitted successfully.
    </div>

    <div id="error" class="success hidden" style="background:#fff1f2;color:#9f1239;border-color:#fecaca;">
      Sorry — there was an error submitting the form. Please try again.
    </div>

    <p class="small">By submitting you agree that the provided info may be used for contact and records.</p>
    <div class="footer">© Shyam Digital</div>
  </div>

  <script>
    // Intercept submit to show thank-you message (works if Formspree returns 200)
    const form = document.getElementById('regForm');
    const thanks = document.getElementById('thanks');
    const error = document.getElementById('error');

    form.addEventListener('submit', async function(e){
      e.preventDefault();
      thanks.classList.add('hidden');
      error.classList.add('hidden');

      // read form action (user must replace with real Formspree endpoint)
      const url = form.action;
      const formData = new FormData(form);

      try {
        const res = await fetch(url, {
          method: 'POST',
          headers: { 'Accept': 'application/json' },
          body: formData
        });

        if (res.ok) {
          form.reset();
          thanks.classList.remove('hidden');
        } else {
          // Formspree returns 422 for validation issues
          const data = await res.json().catch(()=>({}));
          console.error('Server response:', data);
          error.textContent = data.error || 'Submission failed — please try again';
          error.classList.remove('hidden');
        }
      } catch (err) {
        console.error(err);
        error.textContent = 'Network error — please check internet and try again';
        error.classList.remove('hidden');
      }
    });
  </script>
</body>
</html>
