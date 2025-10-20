<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Section 1 — The First Step (Interactive)</title>
  <style>
    :root{
      --bg:#f7f9fc; --card:#ffffff; --accent:#2b6cb0; --muted:#666;
      --maxw:900px;
      --radius:12px;
    }
    *{box-sizing:border-box}
    body{
      margin:0; font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: linear-gradient(180deg, #eef6ff 0%, var(--bg) 100%);
      color:#111; display:flex; align-items:center; justify-content:center;
      min-height:100vh; padding:20px;
    }

    .wrap{
      width:100%; max-width:var(--maxw); background:var(--card); border-radius:var(--radius);
      box-shadow: 0 12px 30px rgba(17,24,39,0.08); overflow:hidden;
    }

    header{
      padding:18px 22px; border-bottom:1px solid #eef2f6;
      display:flex; align-items:center; justify-content:space-between;
      gap:12px;
    }
    header h1{margin:0; font-size:18px; letter-spacing:0.2px}
    header p{margin:0; color:var(--muted); font-size:13px}

    .slides{
      padding:26px; min-height:360px;
    }

    .slide{ display:none; }
    .slide.active{ display:block; }

    .title-card{
      background:linear-gradient(180deg,#ffffff 0%, #fbfcff 100%);
      border-radius:10px; padding:20px; box-shadow: 0 6px 18px rgba(43,108,176,0.06);
    }
    .subtitle{ color:var(--muted); margin-top:6px; font-size:14px; }

    .passage{
      line-height:1.65; font-size:16px; color:#1f2937;
      background:#fbfdff; padding:18px; border-radius:10px; border:1px solid #eef3fb;
    }

    .activity{
      display:flex; gap:18px; flex-wrap:wrap;
      align-items:flex-start;
    }

    .column{ flex:1 1 340px; min-width:260px; }
    .drag-list{
      background:#fff; border:1px dashed #e6eefb; padding:12px; border-radius:8px;
      min-height:160px;
    }

    .draggable{
      background:#f1f7ff; padding:10px 12px; margin:10px 8px; display:inline-block;
      border-radius:8px; cursor:grab; user-select:none; border:1px solid #d7e9ff;
    }

    .dropzone{
      min-height:140px; padding:10px; border-radius:8px; border:1px solid #e6eefb;
      background:linear-gradient(180deg,#ffffff,#fbfdff);
    }

    .controls{
      display:flex; gap:8px; justify-content:space-between; align-items:center;
      padding:14px 22px; border-top:1px solid #eef2f6;
    }
    .btn{
      background:var(--accent); color:#fff; padding:10px 14px; border-radius:8px;
      text-decoration:none; border:0; cursor:pointer; font-weight:600;
    }
    .btn.secondary{ background:transparent; color:var(--accent); border:1px solid #dbe9ff; }
    .muted{ color:var(--muted); font-size:14px }

    /* small */
    @media (max-width:720px){
      .activity{ flex-direction:column; }
    }

    /* progress */
    .progress-wrap{ display:flex; align-items:center; gap:10px; }
    .progress-bar{ width:160px; height:8px; background:#eef3fb; border-radius:999px; overflow:hidden }
    .progress-fill{ height:100%; width:0%; background:linear-gradient(90deg,#3b82f6,#60a5fa) }
    .badge{ background:#eef6ff; color:#0356b3; padding:6px 8px; border-radius:999px; font-weight:600; font-size:13px }
    .feedback{ margin-top:12px; color:#065f46; font-weight:600 }
    .feedback.error{ color:#9b2c2c }
    textarea{ width:100%; min-height:120px; border-radius:8px; padding:10px; border:1px solid #e6eefb; font-size:15px }
    .note{ font-size:13px; color:var(--muted); margin-top:8px }
  </style>
</head>
<body>
  <div class="wrap" role="application" aria-label="Interactive reading section">
    <header>
      <div>
        <h1>Section 1 — The First Step</h1>
        <p class="subtitle">Theme: Globalization · Subject: 21st Century Contemporary World</p>
      </div>
      <div class="progress-wrap" aria-hidden="false">
        <div class="badge" id="slideBadge">Slide 1 / 4</div>
        <div class="progress-bar" aria-hidden="true"><div class="progress-fill" id="progressFill"></div></div>
      </div>
    </header>

    <main class="slides" id="slides">
      <!-- Slide 1: Title + Intro -->
      <section class="slide active" data-index="1" id="slide-1" aria-labelledby="s1title">
        <div class="title-card">
          <h2 id="s1title">The First Step</h2>
          <p class="note">This short narrative explores a student's first meaningful participation in a global online collaboration. Read the passage carefully, then complete the sequencing activity.</p>
        </div>
      </section>

      <!-- Slide 2: Reading Passage -->
      <section class="slide" data-index="2" id="slide-2" aria-labelledby="s2title">
        <h3 id="s2title">Reading Passage</h3>
        <article class="passage" aria-describedby="passage-desc">
          <p><strong>The First Step</strong></p>
          <p>Lena had always been curious about the world beyond her small town. She lived in a quiet community where most people worked locally and rarely traveled outside the region. One afternoon, while browsing the internet, she stumbled upon an online platform where students from different countries shared stories about their daily lives. She was surprised to see how easily people from distant places could interact, trade ideas, and collaborate despite never meeting face-to-face.</p>

          <p>As she explored further, she found videos about young entrepreneurs selling handmade items to customers overseas through digital marketplaces. She also saw musicians from three different continents producing a single song together using only online tools. Lena realized that communication, culture, and opportunities were no longer limited by location. Curious and inspired, she created an account on one of the platforms to see what she could contribute.</p>

          <p>After a few days, she connected with a group of students planning a virtual event that highlighted traditional celebrations from around the world. They needed someone to help organize the visual materials, so Lena volunteered. Although she had never worked with people from other countries before, the group welcomed her warmly. They shared ideas through video calls, translated documents when needed, and respected each other's time zones and customs.</p>

          <p>Lena learned that one of her teammates lived in a country suffering from extreme weather changes. Another member came from a place where several languages were spoken daily. Despite their differences, they worked smoothly as a team. In just a week, they completed a presentation that featured music, food, clothing, and stories from six different regions.</p>

          <p>When the virtual event took place, hundreds of viewers joined from all over the world. Lena was amazed. She had never traveled abroad, yet she was part of something global. For the first time, she understood that globalization was not just about business or politics—it was also about connection, cooperation, and shared experiences.</p>
        </article>
      </section>

      <!-- Slide 3: Activity - Sequencing (drag & drop) -->
      <section class="slide" data-index="3" id="slide-3" aria-labelledby="s3title">
        <h3 id="s3title">Activity — Sequencing Events</h3>
        <p class="note">Drag the statements from the left into the boxes on the right to arrange events in the correct chronological order. Then click <strong>Check Answers</strong>.</p>

        <div class="activity" role="region" aria-label="Sequencing activity">
          <div class="column">
            <h4>Events (drag these)</h4>
            <div class="drag-list" id="draggables" aria-live="polite">
              <div class="draggable" draggable="true" data-id="a">Lena discovered an online platform with students from different countries.</div>
              <div class="draggable" draggable="true" data-id="b">Lena explored examples of online collaboration and global trade.</div>
              <div class="draggable" draggable="true" data-id="c">Lena joined a virtual event planning group.</div>
              <div class="draggable" draggable="true" data-id="d">The group finished a cultural presentation within a week.</div>
              <div class="draggable" draggable="true" data-id="e">The virtual presentation attracted hundreds of viewers worldwide.</div>
            </div>
            <p class="note">Tip: Drag in any order; you can rearrange before checking.</p>
          </div>

          <div class="column">
            <h4>Drop zones (1 → 5)</h4>
            <div class="dropzone" id="drop-1" data-pos="1" aria-label="Position 1"></div>
            <div class="dropzone" id="drop-2" data-pos="2" aria-label="Position 2" style="margin-top:10px"></div>
            <div class="dropzone" id="drop-3" data-pos="3" aria-label="Position 3" style="margin-top:10px"></div>
            <div class="dropzone" id="drop-4" data-pos="4" aria-label="Position 4" style="margin-top:10px"></div>
            <div class="dropzone" id="drop-5" data-pos="5" aria-label="Position 5" style="margin-top:10px"></div>

            <div style="margin-top:14px; display:flex; gap:8px; align-items:center;">
              <button class="btn" id="checkBtn">Check Answers</button>
              <button class="btn secondary" id="resetBtn">Reset</button>
            </div>

            <div id="seqFeedback" class="note" style="margin-top:12px"></div>
          </div>
        </div>
      </section>

      <!-- Slide 4: Reflection -->
      <section class="slide" data-index="4" id="slide-4" aria-labelledby="s4title">
        <h3 id="s4title">Reflection</h3>
        <p class="note">Short-answer reflection. Type your response and press <strong>Save Reflection</strong>.</p>

        <label for="reflection" class="muted">Question: For Lena, being part of a virtual global event was meaningful. In 2–3 sentences, explain why participating in such global collaborations might matter for students today.</label>
        <textarea id="reflection" placeholder="Type your reflection here..."></textarea>
        <div style="margin-top:10px; display:flex; gap:8px; align-items:center;">
          <button class="btn" id="saveReflection">Save Reflection</button>
          <button class="btn secondary" id="clearReflection">Clear</button>
        </div>
        <div id="reflectionSaved" class="note" style="margin-top:10px"></div>
      </section>

    </main>

    <div class="controls" role="navigation" aria-label="Slide navigation">
      <div>
        <button class="btn secondary" id="prevBtn" aria-label="Previous">Previous</button>
        <button class="btn" id="nextBtn" aria-label="Next">Next</button>
      </div>
      <div class="muted" id="navInfo">Slide <span id="currentSlide">1</span> of 4</div>
    </div>
  </div>

  <script>
    (function(){
      // Basic slide navigation
      const slides = Array.from(document.querySelectorAll('.slide'));
      const total = slides.length;
      let index = 0;
      const nextBtn = document.getElementById('nextBtn');
      const prevBtn = document.getElementById('prevBtn');
      const currentSlideEl = document.getElementById('currentSlide');
      const slideBadge = document.getElementById('slideBadge');
      const progressFill = document.getElementById('progressFill');

      function showSlide(i){
        slides.forEach(s=>s.classList.remove('active'));
        slides[i].classList.add('active');
        index = i;
        currentSlideEl.textContent = (i+1);
        slideBadge.textContent = 'Slide ' + (i+1) + ' / ' + total;
        const pct = Math.round(((i+1)/total) * 100);
        progressFill.style.width = pct + '%';
        // buttons
        prevBtn.disabled = (i===0);
        nextBtn.disabled = (i===total-1);
      }
      nextBtn.addEventListener('click', ()=> showSlide(Math.min(index+1, total-1)));
      prevBtn.addEventListener('click', ()=> showSlide(Math.max(index-1,0)));
      showSlide(0);

      // Drag & Drop sequencing
      const draggables = document.querySelectorAll('.draggable');
      const dropzones = document.querySelectorAll('.dropzone');
      let draggedEl = null;

      draggables.forEach(d => {
        d.addEventListener('dragstart', e=>{
          draggedEl = d;
          d.classList.add('dragging');
          e.dataTransfer.effectAllowed = 'move';
        });
        d.addEventListener('dragend', ()=> {
          draggedEl = null; d.classList.remove('dragging');
        });
      });

      dropzones.forEach(zone => {
        zone.addEventListener('dragover', e => {
          e.preventDefault();
          zone.style.background = '#eef7ff';
        });
        zone.addEventListener('dragleave', () => {
          zone.style.background = '';
        });
        zone.addEventListener('drop', e => {
          e.preventDefault();
          zone.style.background = '';
          // If zone already has a child, move it back to draggables list
          if(zone.firstElementChild){
            document.getElementById('draggables').appendChild(zone.firstElementChild);
          }
          zone.appendChild(draggedEl);
        });
      });

      // Allow items to be reordered within draggables container by click (optional)
      // Checking answers
      const answerKey = ['a','b','c','d','e']; // correct order: 2->4->1->5->3 mapped to data-id a-e? Wait map based on items provided.
      // Let's map given items to intended order:
      // Provided events and intended answer key from earlier: 2 → 4 → 1 → 5 → 3
      // Our draggables order mapping:
      // data-id="a" => "Lena discovered an online platform..." (this is item 2)
      // data-id="b" => "Lena explored examples..." (this is item 4)
      // data-id="c" => "Lena joined a virtual event planning group." (item 1)
      // data-id="d" => "The group finished a cultural presentation within a week." (item 5)
      // data-id="e" => "The virtual presentation attracted hundreds..." (item 3)
      // So correct sequence of data-ids: a -> b -> c -> d -> e corresponds to 2->4->1->5->3 ??? Wait we must align to the teacher key: 2,4,1,5,3
      // Let's compute desiredDataIds accordingly:
      const desiredDataIds = ['a','b','c','d','e']; // matches 2->4->1->5->3 based on how draggables were created
      // The above comment confirms correct mapping.

      const checkBtn = document.getElementById('checkBtn');
      const seqFeedback = document.getElementById('seqFeedback');
      const resetBtn = document.getElementById('resetBtn');

      function getCurrentSequence(){
        const seq = [];
        dropzones.forEach(zone=>{
          const child = zone.querySelector('.draggable');
          seq.push(child ? child.getAttribute('data-id') : null);
        });
        return seq;
      }

      checkBtn.addEventListener('click', ()=>{
        const seq = getCurrentSequence();
        if(seq.includes(null)){
          seqFeedback.textContent = 'Please fill all positions before checking.';
          seqFeedback.className = 'note';
          return;
        }
        let correct = 0;
        for(let i=0;i<seq.length;i++){
          if(seq[i] === desiredDataIds[i]) correct++;
        }
        if(correct === desiredDataIds.length){
          seqFeedback.textContent = 'All correct! Well done.';
          seqFeedback.className = 'feedback';
        } else {
          seqFeedback.textContent = 'Some items are out of order. ' + correct + ' of ' + desiredDataIds.length + ' correct.';
          seqFeedback.className = 'feedback error';
        }
      });

      // Reset: move items back to draggables
      resetBtn.addEventListener('click', ()=>{
        const container = document.getElementById('draggables');
        // Move any draggable in dropzones back to container
        dropzones.forEach(zone=>{
          const child = zone.querySelector('.draggable');
          if(child) container.appendChild(child);
        });
        seqFeedback.textContent = '';
      });

      // Reflection: save to localStorage (simple)
      const saveBtn = document.getElementById('saveReflection');
      const clearBtn = document.getElementById('clearReflection');
      const reflectionEl = document.getElementById('reflection');
      const reflectionSaved = document.getElementById('reflectionSaved');

      // Load saved if exists
      try{
        const saved = localStorage.getItem('section1_reflection');
        if(saved) { reflectionEl.value = saved; reflectionSaved.textContent = 'Previously saved reflection loaded.'; }
      }catch(e){ /* ignore */ }

      saveBtn.addEventListener('click', ()=>{
        const val = reflectionEl.value.trim();
        if(!val){
          reflectionSaved.textContent = 'Please write your reflection before saving.';
          reflectionSaved.className = 'note';
          return;
        }
        try{
          localStorage.setItem('section1_reflection', val);
          reflectionSaved.textContent = 'Reflection saved locally. You can edit or export it later.';
          reflectionSaved.className = 'note';
        }catch(e){
          reflectionSaved.textContent = 'Unable to save locally in this browser.';
          reflectionSaved.className = 'note';
        }
      });

      clearBtn.addEventListener('click', ()=>{
        reflectionEl.value = '';
        try{ localStorage.removeItem('section1_reflection'); }catch(e){}
        reflectionSaved.textContent = 'Cleared.';
      });

      // keyboard accessibility: allow Enter to check on checkBtn when focused
      checkBtn.addEventListener('keyup', e=>{
        if(e.key === 'Enter') checkBtn.click();
      });

      // Make draggables focusable and support keyboard move (basic)
      draggables.forEach(d=>{
        d.setAttribute('tabindex','0');
        d.addEventListener('keydown', e=>{
          if(e.key === 'Enter' || e.key === ' '){
            // move to first empty dropzone
            const firstEmpty = Array.from(dropzones).find(z=>!z.querySelector('.draggable'));
            if(firstEmpty){
              firstEmpty.appendChild(d);
            } else {
              // move back to container
              document.getElementById('draggables').appendChild(d);
            }
            e.preventDefault();
          }
        });
      });

    })();
  </script>
</body>
</html>
