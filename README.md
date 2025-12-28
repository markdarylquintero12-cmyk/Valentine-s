<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>LOVE – Valentine’s Message Site</title>
  <meta name="description" content="LOVE is a Valentine’s message site for confessions, crush messages, and anonymous love shipping. Created by MD.">
  <meta name="keywords" content="Valentines, Love, Confession, Crush, Messages">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <link rel="stylesheet" href="style.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
</head>

<body>

<!-- Floating Hearts -->
<div class="hearts"></div>

<!-- HEADER -->
<header>
  <h1>❤️ LOVE ❤️</h1>
  <p>Say what your heart feels this Valentine’s</p>
</header>

<!-- LOGIN SECTION -->
<section class="login">
  <h2>Sign In to Continue</h2>
  <p>Login using your Facebook account to send messages</p>

  <button class="fb-btn">Continue with Facebook</button>
  <button class="google-btn">Continue with Google</button>

  <small>* Login is safe and used only to identify message owners *</small>
</section>

<!-- ABOUT -->
<section class="about">
  <h2>Why This Site Exists</h2>
  <p>
    LOVE was created to give everyone a chance to express feelings they
    cannot say in person. Whether you have a crush, a secret admirer,
    or no crush at all—this site allows messages to be shared, exchanged,
    and shipped anonymously.
  </p>

  <p>
    If you don’t have a crush, don’t worry. LOVE will randomly match
    messages so hearts can still meet.
  </p>

  <p class="creator">Created with love by <strong>MD</strong></p>
</section>

<!-- MESSAGE CREATOR -->
<section class="create">
  <h2>Create Your Valentine Message 💌</h2>

  <textarea placeholder="Write your confession, message, or letter here..."></textarea>

  <select>
    <option>For my crush</option>
    <option>Anonymous confession</option>
    <option>Ship my message randomly</option>
  </select>

  <button class="send-btn">Send Message</button>
</section>

<!-- READY MADE MESSAGES -->
<section class="ready">
  <h2>Ready-Made Valentine Messages 💖</h2>

  <div class="card">“I don’t know how to say this in person, so I’ll let this message speak for my heart.”</div>
  <div class="card">“Every time I see you, my heart forgets how to beat normally.”</div>
  <div class="card">“Maybe I’m not your Valentine yet, but I hope I can be someday.”</div>
  <div class="card">“This message may be anonymous, but my feelings are real.”</div>
  <div class="card">“If love had a name, it would sound like yours.”</div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2025 LOVE – Valentine’s Message Site</p>
  <p>Created by MD | Made with ❤️</p>
</footer>

<script src="script.js"></script>
</body>
</html>
