<template>
  <div class="screen" :data-theme="theme">

    <!-- DASHBOARD -->
    <div v-if="mode==='dash'" class="dash">
      <div class="cefr-hero">
        <div class="cefr-hero-top">
          <div>
            <div class="cefr-title">CEFR Level Tester</div>
            <div class="cefr-sub">Select your target level, then launch your test</div>
          </div>
          <div class="hero-right">
            <div v-if="cefr" class="cefr-selected">
              Target: <strong>{{ cefr }}</strong> — {{ CEFR.find(c=>c.code===cefr)?.name }}
            </div>
            <button class="dm-toggle" @click="toggleTheme">
              {{ theme === 'dark' ? '☀️ Light' : '🌙 Dark' }}
            </button>
          </div>
        </div>
        <div class="cefr-levels">
          <div
            v-for="c in CEFR" :key="c.code"
            class="cl" :class="[c.cls, { picked: cefr===c.code }]"
            @click="cefr = cefr===c.code ? null : c.code"
          >
            <div class="cl-code">{{ c.code }}</div>
            <div class="cl-name">{{ c.name }}</div>
            <div class="cl-desc">{{ c.desc }}</div>
          </div>
        </div>
        <div class="skills-bar">
          <div v-for="s in SKILLS" :key="s.t" class="skill-pill">
            <div class="dot" :style="{ background: s.col }"></div>
            {{ s.h }}
          </div>
        </div>
      </div>

      <div class="action-grid">
        <div class="ac prime">
          <div class="ac-pill">RECOMMENDED</div>
          <div class="ac-icon">⚡</div>
          <h2>Full-Length Practice Test</h2>
          <p>26-minute test — 10 questions per skill across all 6 categories. 60 total questions, 10-second timer each.</p>
          <button class="abtn g" @click="startTest(buildFull(), 1560)">Start full test (26 min)</button>
        </div>
        <div class="ac">
          <div class="ac-icon">🎯</div>
          <h2>Quick skill practice</h2>
          <p>Choose any skill below for a 3-minute practice session — 10 questions with 10-second timer per question.</p>
          <button class="abtn d" @click="startTest(buildPractice('vocabulary'), 180)">Launch vocabulary practice</button>
        </div>
      </div>

      <div class="sec-lbl">Practice a specific skill</div>
      <div class="sk-grid">
        <div v-for="s in SKILLS" :key="s.t" class="sk" @click="startTest(buildPractice(s.t), 180)">
          <div class="sk-ic">{{ s.ico }}</div>
          <div><h3>{{ s.h }}</h3><span>{{ s.s }}</span></div>
        </div>
      </div>
    </div>

    <!-- TEST ENGINE -->
    <template v-else-if="mode==='test' && currentQ">
      <nav class="topbar">
        <button class="xbtn" @click="doExit">✕</button>
        <div class="prog-wrap">
          <div class="prog-meta">
            <span>{{ currentSkill.ico }} {{ currentSkill.h }}</span>
            <span>{{ qi+1 }} / {{ questions.length }}</span>
          </div>
          <div class="prog-track">
            <div class="prog-fill" :style="{ width: progress+'%' }"></div>
          </div>
        </div>
        <div class="timer-box" :class="{ danger: timeLeft<=60 }">
          <span class="tlbl">Total</span>
          <span class="tnum">{{ formattedTime }}</span>
        </div>
        <div class="timer-ring" :class="{ danger: qTimer<=3 }">
          <svg width="52" height="52" viewBox="0 0 52 52">
            <circle cx="26" cy="26" r="22" fill="none" stroke="#e2e8f0" stroke-width="4"/>
            <circle cx="26" cy="26" r="22" fill="none" :stroke="qTimer<=3?'#dc2626':'#58cc02'" stroke-width="4"
              stroke-linecap="round"
              :style="{ strokeDasharray: timerCirc, strokeDashoffset: timerOffset, transform:'rotate(-90deg)', transformOrigin:'26px 26px', transition:'stroke-dashoffset .9s linear' }"
            />
          </svg>
          <div class="timer-num">{{ qTimer }}</div>
          <div class="qclock">sec</div>
        </div>
      </nav>

      <div class="engine">
        <transition name="fadein" mode="out-in">
          <div :key="qi" class="task">
            <span class="mod-badge">{{ currentSkill.ico }} {{ currentSkill.h }}</span>
            <div class="qnum">Question {{ qi+1 }} of {{ questions.length }}</div>
            <h2 class="tq">{{ currentQ.q }}</h2>

            <!-- VOCABULARY -->
            <div v-if="currentQ.type==='vocabulary'" class="vgrid">
              <button
                v-for="w in currentQ.words" :key="w"
                class="vt" :class="{ sel: currAns.vocab.includes(w) }"
                @click="togVocab(w)"
              >{{ w }}</button>
            </div>

            <!-- LISTENING -->
            <div v-else-if="currentQ.type==='listening'" class="ahub">
              <div style="display:flex;flex-direction:column;align-items:center;gap:8px">
                <button class="spkbtn" :disabled="replays===0" @click="doPlay">
                  <svg viewBox="0 0 24 24"><path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02zM14 3.23v2.06c2.89.86 5 3.54 5 6.71s-2.11 5.85-5 6.71v2.06c4.01-.91 7-4.49 7-8.77s-2.99-7.86-7-8.77z"/></svg>
                </button>
                <span class="rpl-lbl">Replays left: <strong>{{ replays }}</strong></span>
              </div>
              <textarea class="ta" v-model="currAns.dict" placeholder="Type exactly what you hear..." spellcheck="false"></textarea>
            </div>

            <!-- GRAMMAR -->
            <div v-else-if="currentQ.type==='grammar'" class="cbox">
              <p class="cpara" v-html="grammarHTML"></p>
            </div>

            <!-- SPEAKING -->
            <div v-else-if="currentQ.type==='speaking'" class="spkwrap">
              <p class="spkquote">{{ currentQ.prompt }}</p>
              <div style="display:flex;flex-direction:column;align-items:center;gap:8px">
                <button class="micbtn" :class="{ rec: isRec }" @click="togRec">
                  <svg viewBox="0 0 24 24"><path d="M12 14c1.66 0 3-1.34 3-3V5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3zm5.3-3c0 3-2.54 5.1-5.3 5.1S6.7 14 6.7 11H5c0 3.41 2.72 6.23 6 6.72V21h2v-3.28c3.28-.48 6-3.3 6-6.72h-1.7z"/></svg>
                </button>
                <span class="miclbl">{{ isRec ? 'Recording... tap to stop' : 'Tap mic to start recording' }}</span>
                <span v-if="currAns.spoken" style="color:#16a34a;font-weight:700;font-size:.85rem">✓ Captured</span>
              </div>
            </div>

            <!-- WRITING -->
            <div v-else-if="currentQ.type==='writing'" class="wrgrid">
              <div class="imgpanel">
                <svg v-if="currentQ.imgType==='nature'" viewBox="0 0 120 100" width="130">
                  <circle cx="60" cy="35" r="20" fill="#84D8FF" opacity=".7"/>
                  <polygon points="15,92 60,46 105,92" fill="#58CC02"/>
                  <polygon points="45,92 76,62 112,92" fill="#46A302"/>
                </svg>
                <svg v-else-if="currentQ.imgType==='city'" viewBox="0 0 120 100" width="130">
                  <rect x="10" y="50" width="20" height="45" fill="#94a3b8"/>
                  <rect x="35" y="35" width="18" height="60" fill="#64748b"/>
                  <rect x="58" y="45" width="22" height="50" fill="#94a3b8"/>
                  <rect x="85" y="30" width="16" height="65" fill="#475569"/>
                  <rect x="0" y="92" width="120" height="8" fill="#1e293b"/>
                </svg>
                <svg v-else viewBox="0 0 120 100" width="130">
                  <rect x="18" y="18" width="38" height="38" fill="#ff9600" opacity=".7" rx="4"/>
                  <circle cx="78" cy="55" r="24" fill="#1899d6" opacity=".6"/>
                  <polygon points="8,90 52,54 96,90" fill="#58cc02" opacity=".8"/>
                </svg>
                <span class="img-hint">[Prompt image]</span>
              </div>
              <div>
                <textarea class="ta" style="height:200px" v-model="currAns.writing" placeholder="Write your description in complete sentences..." spellcheck="true"></textarea>
                <div class="wc">Characters: {{ currAns.writing.length }}</div>
              </div>
            </div>

            <!-- READING -->
            <div v-else-if="currentQ.type==='reading'" class="rdgrid">
              <div class="passage">{{ currentQ.passage }}</div>
              <div class="opts">
                <button
                  v-for="(o, i) in currentQ.options" :key="i"
                  class="vt" :class="{ sel: currAns.ropt===i }"
                  @click="currAns.ropt = i"
                >{{ o }}</button>
              </div>
            </div>

          </div>
        </transition>
      </div>

      <footer class="footer">
        <div class="footer-in">
          <button class="skip" @click="advQ">Skip →</button>
          <button class="nxt" @click="advQ">Next →</button>
        </div>
      </footer>
    </template>

    <!-- SUMMARY -->
    <div v-else-if="mode==='summary'" class="sumwrap">
      <div class="seal">
        <svg viewBox="0 0 24 24"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/></svg>
      </div>
      <h1 class="sum-title">Test Completed!</h1>
      <p class="sum-sub">
        Total score: <strong>{{ finalScore }}</strong> points · {{ answers.length }} questions
      </p>
      <div class="ev-card">
        <div class="ev-hd">YOUR CEFR PERFORMANCE REMARK</div>
        <span class="lvbadge" :class="level.cls">{{ level.tier }}</span>
        <h2 class="ev-title">{{ level.heading }}</h2>
        <p class="ev-desc">{{ level.desc }}</p>
        <div class="srange">Estimated DET score: <strong>{{ level.range }}</strong></div>
      </div>
      <div class="sec-lbl" style="text-align:left;margin-top:20px">Skill breakdown</div>
      <div class="score-grid">
        <div v-for="s in SKILLS" :key="s.t" class="sg">
          <div class="sg-num" :style="{ color: s.col }">{{ skillScore(s.t) }}</div>
          <div class="sg-lbl">{{ s.ico }} {{ s.h }}</div>
        </div>
      </div>
      <button class="abtn g home-btn" @click="goHome">Back to dashboard</button>
    </div>

  </div>
</template>

<script lang="ts">
import { defineComponent, ref, computed, reactive, onMounted, onUnmounted } from 'vue';

interface Blank { pre: string; ans: string; suf: string; }
interface Question {
  type: 'vocabulary'|'listening'|'grammar'|'speaking'|'writing'|'reading';
  q: string;
  words?: string[]; correct?: string[]|number;
  audio?: string; ans?: string;
  blanks?: Blank[]; display?: string; sentence?: string;
  prompt?: string;
  imgType?: string;
  passage?: string; options?: string[];
}

const QB: Record<string, Question[]> = {
  vocabulary: [
    { type:'vocabulary', q:'Select all real English words', words:['Phenomenon','Kinetical','Arbitrary','Glabberish','Plausible','Synthesist'], correct:['Phenomenon','Arbitrary','Plausible'] },
    { type:'vocabulary', q:'Pick the genuine English vocabulary words', words:['Cogent','Flibberish','Resilient','Obledge','Pragmatic','Zandulous'], correct:['Cogent','Resilient','Pragmatic'] },
    { type:'vocabulary', q:'Which words exist in English?', words:['Lucid','Verbose','Mendable','Ephemeral','Blandify','Taciturn'], correct:['Lucid','Verbose','Ephemeral','Taciturn'] },
    { type:'vocabulary', q:'Select only real English words', words:['Eloquent','Pertinax','Ambiguous','Frobulate','Diligent','Grumbit'], correct:['Eloquent','Ambiguous','Diligent'] },
    { type:'vocabulary', q:'Choose the valid English words', words:['Tenacious','Splondid','Innovative','Zorbify','Meticulous','Blagnor'], correct:['Tenacious','Innovative','Meticulous'] },
    { type:'vocabulary', q:'Identify the real words below', words:['Profound','Glorbish','Substantial','Wazzify','Coherent','Flumbit'], correct:['Profound','Substantial','Coherent'] },
    { type:'vocabulary', q:'Select all genuine English words', words:['Pervasive','Obsolete','Grindax','Authentic','Zumple','Vibrant'], correct:['Pervasive','Obsolete','Authentic','Vibrant'] },
    { type:'vocabulary', q:'Which of these are real English words?', words:['Scrutinize','Frumble','Articulate','Blixor','Concise','Gorbify'], correct:['Scrutinize','Articulate','Concise'] },
    { type:'vocabulary', q:'Pick the words found in an English dictionary', words:['Discern','Glorpify','Manifest','Swindax','Eloquence','Flibnort'], correct:['Discern','Manifest','Eloquence'] },
    { type:'vocabulary', q:'Select real English vocabulary', words:['Ambivalent','Zorblex','Conscientious','Blandok','Robust','Plixify'], correct:['Ambivalent','Conscientious','Robust'] },
  ],
  listening: [
    { type:'listening', q:'Type the sentence you hear', audio:'It is essential to back up your data configurations regularly.' },
    { type:'listening', q:'Listen carefully and type what you hear', audio:'The committee reached a unanimous decision after hours of deliberation.' },
    { type:'listening', q:'Type the exact statement from the audio', audio:'Sustainable energy solutions are critical for future generations.' },
    { type:'listening', q:'Write down what you hear in the audio', audio:'The researchers published their findings in a peer-reviewed journal.' },
    { type:'listening', q:'Type the sentence spoken in the audio', audio:'Advanced machine learning algorithms can process vast amounts of data.' },
    { type:'listening', q:'Transcribe what you hear accurately', audio:'The government announced new policies to address climate change.' },
    { type:'listening', q:'Write the sentence you hear word for word', audio:'International cooperation is essential for solving global problems.' },
    { type:'listening', q:'Type the complete sentence from the audio', audio:'Economic growth depends on innovation and skilled workforce development.' },
    { type:'listening', q:'Listen and write down what is said', audio:'The cultural heritage of ancient civilizations continues to influence modern society.' },
    { type:'listening', q:'Transcribe the audio sentence precisely', audio:'Scientific research requires careful methodology and peer collaboration.' },
  ],
  grammar: [
    { type:'grammar', q:'Fill in the missing letters', sentence:'', display:'Scientists bel{0} that climate change is accelerating.', blanks:[{pre:'bel',ans:'ieve',suf:''}] },
    { type:'grammar', q:'Complete the word with the correct letters', sentence:'', display:'The organ{0} announced major restructuring plans.', blanks:[{pre:'organ',ans:'ization',suf:''}] },
    { type:'grammar', q:'Type the missing letters to form a correct word', sentence:'', display:'The committee made a thor{0} investigation of the issue.', blanks:[{pre:'thor',ans:'ough',suf:''}] },
    { type:'grammar', q:'Fill in the blank with the correct letters', sentence:'', display:'The new technol{0} has transformed modern communication.', blanks:[{pre:'technol',ans:'ogy',suf:''}] },
    { type:'grammar', q:'Complete the missing letters in the word', sentence:'', display:'Her contrib{0} to the project was invaluable to everyone.', blanks:[{pre:'contrib',ans:'ution',suf:''}] },
    { type:'grammar', q:'Type the letters needed to complete the word', sentence:'', display:'The govern{0} implemented new environmental regulations.', blanks:[{pre:'govern',ans:'ment',suf:''}] },
    { type:'grammar', q:'Fill the blank to complete the word correctly', sentence:'', display:'Academic achiev{0} requires consistent effort and dedication.', blanks:[{pre:'achiev',ans:'ement',suf:''}] },
    { type:'grammar', q:'Complete the word by adding the missing letters', sentence:'', display:'The educat{0} system needs significant reform and investment.', blanks:[{pre:'educat',ans:'ion',suf:''}] },
    { type:'grammar', q:'Type the missing letters to complete the word', sentence:'', display:'His explan{0} of the concept was clear and concise.', blanks:[{pre:'explan',ans:'ation',suf:''}] },
    { type:'grammar', q:'Add the correct letters to finish the word', sentence:'', display:'The informat{0} provided was accurate and well-researched.', blanks:[{pre:'informat',ans:'ion',suf:''}] },
  ],
  speaking: [
    { type:'speaking', q:'Read this sentence aloud into your microphone', prompt:'"In contemporary society, technological innovation is accelerating at an exponential rate."' },
    { type:'speaking', q:'Speak this passage clearly and fluently', prompt:'"Sustainable development requires balancing economic growth with environmental preservation."' },
    { type:'speaking', q:'Read the following statement aloud', prompt:'"The rapid advancement of artificial intelligence poses both opportunities and ethical challenges."' },
    { type:'speaking', q:'Say this sentence aloud with clear pronunciation', prompt:'"International cooperation is essential for addressing global climate change effectively."' },
    { type:'speaking', q:'Read this quote aloud into your microphone', prompt:'"Education is the most powerful weapon which you can use to change the world."' },
    { type:'speaking', q:'Speak this sentence clearly and expressively', prompt:'"The transition to renewable energy sources is crucial for a sustainable future."' },
    { type:'speaking', q:'Read the following passage aloud', prompt:'"Critical thinking and problem-solving skills are essential in the modern workplace."' },
    { type:'speaking', q:'Say this statement aloud with proper intonation', prompt:'"Cultural diversity enriches society by bringing together different perspectives and ideas."' },
    { type:'speaking', q:'Read this sentence aloud as clearly as possible', prompt:'"Scientific research and innovation drive economic growth and societal progress."' },
    { type:'speaking', q:'Speak this passage with confidence and clarity', prompt:'"The ability to communicate effectively is one of the most valuable professional skills."' },
  ],
  writing: [
    { type:'writing', q:'Write 2-3 sentences describing what you see', imgType:'nature' },
    { type:'writing', q:'Describe the abstract image in complete sentences', imgType:'abstract' },
    { type:'writing', q:'Write a paragraph describing the scene', imgType:'city' },
    { type:'writing', q:'Describe the image using academic vocabulary', imgType:'chart' },
    { type:'writing', q:'Write sentences about what the image depicts', imgType:'nature' },
    { type:'writing', q:'Describe the visual content in the image below', imgType:'abstract' },
    { type:'writing', q:'Write a description using proper grammar', imgType:'city' },
    { type:'writing', q:'Describe what you observe in the image', imgType:'chart' },
    { type:'writing', q:'Write descriptive sentences about the image', imgType:'nature' },
    { type:'writing', q:'Compose a written description of the image', imgType:'abstract' },
  ],
  reading: [
    { type:'reading', q:'Choose the most logical conclusion', passage:'Organizations adopting automation without workforce training face productivity gaps. Companies investing in reskilling see higher employee retention.', options:['Automation removes all need for human workers.','Investing in training improves outcomes when implementing automation.','Companies should avoid automation to protect workers.'], correct:1 },
    { type:'reading', q:'Select the best summary of the passage', passage:'Early multilingual exposure enhances cognitive flexibility, executive function, and academic performance across multiple disciplines.', options:['Adult language learning equals childhood exposure benefits.','Early multilingual experience positively correlates with cognitive development.','Monolingual children outperform multilingual peers academically.'], correct:1 },
    { type:'reading', q:'Which statement best completes the passage?', passage:'Falling costs of solar and wind energy are driving the global shift to renewables. Many nations are setting ambitious carbon neutrality targets.', options:['Fossil fuels remain more cost-effective than renewables.','Falling costs and policy goals are accelerating the energy transition.','Renewable energy cannot meet modern industrial demands.'], correct:1 },
    { type:'reading', q:'Choose the conclusion best supported by the passage', passage:'Remote work increased employee flexibility and reduced commuting stress. However, workers report challenges separating professional and personal boundaries.', options:['Remote work is universally superior to office-based employment.','Remote work offers benefits but introduces new work-life challenges.','In-person work leads to better mental health outcomes overall.'], correct:1 },
    { type:'reading', q:'Which answer best summarizes the passage?', passage:'Antibiotic resistance is a growing global public health crisis. Overuse in medicine and agriculture are the major contributing factors.', options:['Antibiotics are becoming more effective through innovation.','Misuse of antibiotics across sectors is driving dangerous resistance.','Antibiotic resistance only affects developing countries.'], correct:1 },
    { type:'reading', q:'Select the statement best following from the passage', passage:'Urbanization is accelerating globally, with over half the world living in cities. This places increasing pressure on infrastructure and services.', options:['Rural areas will soon become completely uninhabited.','Rapid urbanization creates infrastructure and service challenges.','City governments have managed all urban growth challenges.'], correct:1 },
    { type:'reading', q:'Choose the most logical conclusion', passage:'Mental health awareness has grown significantly. Workplaces are implementing wellness programs to support employee wellbeing.', options:['Mental health issues are only treated through medication.','Growing awareness is driving organizational support for mental health.','Workplace wellness programs have no measurable impact.'], correct:1 },
    { type:'reading', q:'Select the statement best supported by the passage', passage:'Ocean plastic pollution threatens marine biodiversity and enters the human food chain through microplastics. International limits on plastic are still limited.', options:['Plastic pollution has no significant impact on marine ecosystems.','Plastic pollution poses serious ecological and human health risks.','International agreements have resolved the ocean plastic crisis.'], correct:1 },
    { type:'reading', q:'Choose the conclusion that best follows the passage', passage:'Social media algorithms maximize engagement through emotionally charged content. Research links this to increased political polarization.', options:['Social media companies actively reduce political polarization.','Engagement-focused algorithms may be contributing to societal division.','Political polarization is unrelated to social media.'], correct:1 },
    { type:'reading', q:'Which statement best completes this passage?', passage:'Electric vehicles are gaining market share as battery technology improves and charging infrastructure expands. Consumer range anxiety remains a barrier.', options:['EVs will replace all fossil fuel vehicles within five years.','EV adoption is growing but infrastructure and range remain obstacles.','Internal combustion engines are becoming more popular than EVs.'], correct:1 },
  ],
};

export default defineComponent({
  name: 'DETProV3',
  setup() {
    const CEFR = [
      {code:'A1',name:'Starter',desc:'Basic words',cls:'a1'},
      {code:'A2',name:'Elementary',desc:'Simple phrases',cls:'a2'},
      {code:'B1',name:'Intermediate',desc:'Main ideas',cls:'b1'},
      {code:'B2',name:'Upper-Int',desc:'Complex topics',cls:'b2'},
      {code:'C1',name:'Advanced',desc:'Fluent & precise',cls:'c1'},
      {code:'C2',name:'Mastery',desc:'Expert level',cls:'c2'},
    ];
    const SKILLS = [
      {t:'vocabulary',ico:'🔤',h:'Vocabulary',s:'Lexical selection',col:'#7c3aed'},
      {t:'listening',ico:'🎧',h:'Listening',s:'Aural dictation',col:'#2563eb'},
      {t:'grammar',ico:'🧩',h:'Grammar',s:'Cloze completion',col:'#16a34a'},
      {t:'speaking',ico:'🎙️',h:'Speaking',s:'Read aloud',col:'#ea580c'},
      {t:'writing',ico:'✍️',h:'Writing',s:'Image description',col:'#db2777'},
      {t:'reading',ico:'📖',h:'Reading',s:'Comprehension',col:'#0891b2'},
    ];

    // ── Theme ──────────────────────────────────────────────────────────────
    const theme = ref<'light'|'dark'>('light');

    function toggleTheme() {
      theme.value = theme.value === 'dark' ? 'light' : 'dark';
    }

    onMounted(() => {
      if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
        theme.value = 'dark';
      }
    });

    // ── State ──────────────────────────────────────────────────────────────
    const mode = ref<'dash'|'test'|'summary'>('dash');
    const cefr = ref<string|null>(null);
    const questions = ref<Question[]>([]);
    const qi = ref(0);
    const timeLeft = ref(1560);
    const qTimer = ref(10);
    const isRec = ref(false);
    const replays = ref(2);
    const answers = ref<{q:Question,ans:any}[]>([]);
    let ticker: ReturnType<typeof setInterval>|null = null;
    let qticker: ReturnType<typeof setInterval>|null = null;

    const currAns = reactive({
      vocab:[] as string[],
      dict:'',
      cloze:['','','',''],
      spoken:false,
      writing:'',
      ropt:null as number|null
    });

    // ── Computed ───────────────────────────────────────────────────────────
    const currentQ = computed(() => questions.value[qi.value]);

    const currentSkill = computed(() =>
      SKILLS.find(s => s.t === currentQ.value?.type) ?? SKILLS[0]
    );

    const progress = computed(() =>
      Math.round((qi.value / Math.max(questions.value.length, 1)) * 100)
    );

    const formattedTime = computed(() => {
      const m = Math.floor(timeLeft.value / 60);
      const s = timeLeft.value % 60;
      return `${m}:${s < 10 ? '0' + s : s}`;
    });

    const timerCirc = computed(() => `${2 * Math.PI * 22}`);

    const timerOffset = computed(() =>
      `${2 * Math.PI * 22 * (1 - qTimer.value / 10)}`
    );

    const grammarHTML = computed(() => {
      const q = currentQ.value;
      if (!q?.display) return '';
      let s = q.display;
      (q.blanks || []).forEach((b, i) => {
        s = s.replace(
          `{${i}}`,
          `<input class="cin" id="cl${i}" value="${currAns.cloze[i] || ''}"
            style="width:${Math.max(b.ans.length * 13 + 8, 36)}px"
            maxlength="${b.ans.length + 2}">`
        );
      });
      return s;
    });

    const finalScore = computed(() => {
      let pts = 0;
      answers.value.forEach(({ q, ans }) => {
        if (q.type === 'vocabulary') {
          ans.vocab.forEach((w: string) => {
            if ((q.correct as string[]).includes(w)) pts += 2; else pts -= 1;
          });
        } else if (q.type === 'listening') {
          const l = ans.dict.trim().length;
          if (l > 30) pts += 4; else if (l > 8) pts += 2;
        } else if (q.type === 'grammar') {
          (q.blanks || []).forEach((b: Blank, i: number) => {
            if (ans.cloze[i]?.toLowerCase() === b.ans.toLowerCase()) pts += 3;
          });
        } else if (q.type === 'speaking') {
          if (ans.spoken) pts += 3;
        } else if (q.type === 'writing') {
          if (ans.writing.length > 60) pts += 4;
          else if (ans.writing.length > 20) pts += 2;
        } else if (q.type === 'reading') {
          if (ans.ropt === q.correct) pts += 4;
        }
      });
      return pts;
    });

    const level = computed(() => {
      const p = finalScore.value;
      if (p >= 120) return {
        tier: 'Advanced (C1/C2)', heading: 'Expert Communicator',
        desc: 'You understand virtually everything heard or read and express yourself fluently and spontaneously.',
        cls: 'adv', range: '130–160'
      };
      if (p >= 60) return {
        tier: 'Intermediate (B1/B2)', heading: 'Competent Professional',
        desc: 'You understand main ideas of complex text and can interact with reasonable fluency on familiar topics.',
        cls: 'int', range: '85–125'
      };
      return {
        tier: 'Beginner (A1/A2)', heading: 'Novice Practitioner',
        desc: 'You can communicate in simple situations. Focused practice on vocabulary and grammar will help.',
        cls: 'beg', range: '10–80'
      };
    });

    // ── Helpers ────────────────────────────────────────────────────────────
    function resetAns() {
      currAns.vocab = [];
      currAns.dict = '';
      currAns.cloze = ['', '', '', ''];
      currAns.spoken = false;
      currAns.writing = '';
      currAns.ropt = null;
    }

    function buildFull(): Question[] {
      const out: Question[] = [];
      ['vocabulary','listening','grammar','speaking','writing','reading']
        .forEach(t => QB[t].forEach(q => out.push({ ...q })));
      return out;
    }

    function buildPractice(type: string): Question[] {
      return QB[type].map(q => ({ ...q }));
    }

    function startQTimer() {
      clearInterval(qticker!);
      qTimer.value = 10;
      qticker = setInterval(() => {
        qTimer.value--;
        if (qTimer.value <= 0) { clearInterval(qticker!); advQ(); }
      }, 1000);
    }

    function startTest(qs: Question[], secs: number) {
      mode.value = 'test';
      questions.value = qs;
      qi.value = 0;
      answers.value = [];
      timeLeft.value = secs;
      replays.value = 2;
      isRec.value = false;
      resetAns();
      clearInterval(ticker!);
      clearInterval(qticker!);
      ticker = setInterval(() => {
        timeLeft.value--;
        if (timeLeft.value <= 0) {
          clearInterval(ticker!);
          clearInterval(qticker!);
          mode.value = 'summary';
        }
      }, 1000);
      startQTimer();
    }

    function advQ() {
      clearInterval(qticker!);
      const q = currentQ.value;
      if (!q) return;
      answers.value.push({ q, ans: JSON.parse(JSON.stringify(currAns)) });
      qi.value++;
      resetAns();
      replays.value = 2;
      isRec.value = false;
      if (qi.value >= questions.value.length) {
        clearInterval(ticker!);
        mode.value = 'summary';
        return;
      }
      startQTimer();
    }

    function togVocab(w: string) {
      const i = currAns.vocab.indexOf(w);
      if (i > -1) currAns.vocab.splice(i, 1); else currAns.vocab.push(w);
    }

    function doPlay() {
      const q = currentQ.value;
      if (replays.value > 0 && q?.audio) {
        replays.value--;
        const u = new SpeechSynthesisUtterance(q.audio);
        u.lang = 'en-US';
        u.rate = 0.85;
        window.speechSynthesis.speak(u);
      }
    }

    function togRec() {
      isRec.value = !isRec.value;
      if (!isRec.value) currAns.spoken = true;
    }

    function doExit() {
      if (confirm('Exit test? Progress will be lost.')) {
        clearInterval(ticker!);
        clearInterval(qticker!);
        mode.value = 'dash';
      }
    }

    function goHome() {
      clearInterval(ticker!);
      clearInterval(qticker!);
      mode.value = 'dash';
      qi.value = 0;
      answers.value = [];
      resetAns();
    }

    function skillScore(t: string) {
      let sc = 0;
      answers.value.filter(a => a.q.type === t).forEach(({ q, ans }) => {
        if (t === 'vocabulary') {
          ans.vocab.forEach((w: string) => {
            if ((q.correct as string[]).includes(w)) sc++;
          });
        } else if (t === 'listening' && ans.dict.trim().length > 15) sc++;
        else if (t === 'grammar') {
          (q.blanks || []).forEach((b: Blank, i: number) => {
            if (ans.cloze[i]?.toLowerCase() === b.ans.toLowerCase()) sc++;
          });
        } else if (t === 'speaking' && ans.spoken) sc++;
        else if (t === 'writing' && ans.writing.length > 40) sc++;
        else if (t === 'reading' && ans.ropt === q.correct) sc++;
      });
      return sc;
    }

    onUnmounted(() => {
      clearInterval(ticker!);
      clearInterval(qticker!);
    });

    return {
      CEFR, SKILLS, theme, toggleTheme,
      mode, cefr, questions, qi, timeLeft, qTimer, isRec, replays, answers, currAns,
      currentQ, currentSkill, progress, formattedTime, timerCirc, timerOffset,
      grammarHTML, finalScore, level,
      buildFull, buildPractice, startTest, advQ, togVocab, doPlay, togRec,
      doExit, goHome, skillScore,
    };
  }
});
</script>

<style scoped>
/* ─── CSS Variables (Light + Dark) ─────────────────────────────────────── */
.screen {
  --bg:          #f0f2f5;
  --surface:     #ffffff;
  --border:      #e2e8f0;
  --text:        #1e293b;
  --muted:       #64748b;
  --hint:        #94a3b8;
  --green:       #58cc02;
  --green-d:     #46a302;
  --blue:        #1899d6;
  --blue-bg:     #ddf4ff;
  --blue-text:   #0369a1;
  --blue-border: #1899d6;
  --red:         #dc2626;
  --info-bg:     #eff6ff;
  --info-text:   #1d4ed8;
  --info-border: #bfdbfe;
  --pill-bg:     #f1f5f9;
}
.screen[data-theme="dark"] {
  --bg:          #0f172a;
  --surface:     #1e293b;
  --border:      #334155;
  --text:        #f1f5f9;
  --muted:       #94a3b8;
  --hint:        #64748b;
  --blue-bg:     #1e3a5f;
  --blue-text:   #7dd3fc;
  --blue-border: #2563eb;
  --info-bg:     #1e3a5f;
  --info-text:   #93c5fd;
  --info-border: #1d4ed8;
  --pill-bg:     #334155;
}

/* ─── Base ──────────────────────────────────────────────────────────────── */
* { box-sizing: border-box; }
.screen {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--bg);
  color: var(--text);
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  transition: background .25s, color .25s;
}

/* ─── Dark Mode Toggle ──────────────────────────────────────────────────── */
.hero-right {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}
.dm-toggle {
  background: var(--pill-bg);
  border: 1.5px solid var(--border);
  border-radius: 10px;
  padding: 7px 14px;
  cursor: pointer;
  font-size: .82rem;
  font-weight: 700;
  color: var(--muted);
  transition: background .2s, color .2s;
  white-space: nowrap;
}
.dm-toggle:hover { color: var(--text); background: var(--border); }

/* ─── Dashboard ─────────────────────────────────────────────────────────── */
.dash {
  max-width: 860px;
  margin: 0 auto;
  padding: 24px 16px 40px;
  width: 100%;
}

.cefr-hero {
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 20px;
  padding: 28px;
  margin-bottom: 20px;
}
.cefr-hero-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 20px;
}
.cefr-title { font-size: 1.25rem; font-weight: 800; color: var(--text); }
.cefr-sub   { font-size: .82rem; color: var(--muted); margin-top: 3px; }
.cefr-selected {
  background: var(--blue-bg);
  border: 1.5px solid var(--blue-border);
  border-radius: 12px;
  padding: 8px 16px;
  font-size: .85rem;
  font-weight: 700;
  color: var(--blue-text);
}

/* CEFR grid – 6 cols → 3 → 2 */
.cefr-levels {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 10px;
  margin-bottom: 18px;
}
@media (max-width: 600px) { .cefr-levels { grid-template-columns: repeat(3, 1fr); } }
@media (max-width: 380px) { .cefr-levels { grid-template-columns: repeat(2, 1fr); } }

.cl {
  border: 2px solid var(--border);
  border-radius: 14px;
  padding: 14px 8px;
  text-align: center;
  cursor: pointer;
  transition: all .18s;
  background: var(--pill-bg);
}
.cl:hover  { transform: translateY(-3px); border-color: var(--blue); }
.cl.picked { border-color: var(--blue); background: var(--blue-bg); }
.cl-code { font-size: 1.4rem; font-weight: 900; margin-bottom: 3px; }
.cl-name { font-size: .68rem; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: .04em; }
.cl-desc { font-size: .63rem; color: var(--hint); margin-top: 3px; }
.a1 .cl-code{color:#dc2626} .a2 .cl-code{color:#ea580c} .b1 .cl-code{color:#d97706}
.b2 .cl-code{color:#16a34a} .c1 .cl-code{color:#2563eb} .c2 .cl-code{color:#7c3aed}

.skills-bar { display: flex; gap: 8px; flex-wrap: wrap; }
.skill-pill {
  display: flex; align-items: center; gap: 6px;
  padding: 7px 13px; border-radius: 30px;
  border: 1.5px solid var(--border);
  background: var(--surface);
  font-size: .82rem; font-weight: 600; color: var(--muted);
}
.dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }

/* Action cards – 2 cols → 1 */
.action-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin-bottom: 20px;
}
@media (max-width: 560px) { .action-grid { grid-template-columns: 1fr; } }

.ac {
  background: var(--surface);
  border: 1.5px solid var(--border);
  border-radius: 18px;
  padding: 24px;
  position: relative;
  display: flex;
  flex-direction: column;
}
.ac.prime { border-color: var(--green); }
.ac-pill {
  position: absolute; top: 14px; right: 14px;
  background: #dcfce7; color: #15803d;
  font-size: .7rem; font-weight: 700;
  padding: 3px 10px; border-radius: 20px;
}
.ac-icon { font-size: 2rem; margin-bottom: 10px; }
.ac h2   { font-size: 1.1rem; font-weight: 800; margin-bottom: 8px; color: var(--text); }
.ac p    { color: var(--muted); font-size: .85rem; line-height: 1.55; margin-bottom: 18px; flex: 1; }

.abtn {
  border: none; width: 100%; padding: 13px;
  border-radius: 13px; font-size: .9rem;
  font-weight: 800; cursor: pointer; color: #fff; letter-spacing: .03em;
}
.abtn.g { background: var(--green); box-shadow: 0 4px 0 var(--green-d); }
.abtn.d { background: #334155;      box-shadow: 0 4px 0 #1e293b; }
.abtn:active { transform: translateY(3px); box-shadow: none; }

.sec-lbl { font-size: .95rem; font-weight: 800; margin-bottom: 12px; color: var(--text); }

/* Skill grid – 3 cols → 2 → 1 */
.sk-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
@media (max-width: 560px) { .sk-grid { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 360px) { .sk-grid { grid-template-columns: 1fr; } }

.sk {
  background: var(--surface); border: 1.5px solid var(--border);
  border-radius: 14px; padding: 14px;
  display: flex; align-items: center; gap: 12px;
  cursor: pointer; transition: all .18s;
}
.sk:hover { transform: translateY(-2px); border-color: var(--blue); }
.sk-ic  { font-size: 1.5rem; }
.sk h3  { font-size: .92rem; font-weight: 700; margin-bottom: 2px; color: var(--text); }
.sk span{ font-size: .73rem; color: var(--muted); }

/* ─── Test Engine ───────────────────────────────────────────────────────── */
.topbar {
  background: var(--surface);
  border-bottom: 1.5px solid var(--border);
  padding: 10px 16px;
  display: flex;
  align-items: center;
  gap: 10px;
  position: sticky;
  top: 0;
  z-index: 10;
}

.xbtn {
  background: none; border: 1.5px solid var(--border); border-radius: 8px;
  width: 34px; height: 34px; flex-shrink: 0;
  cursor: pointer; display: flex; align-items: center; justify-content: center;
  font-size: 1.1rem; color: var(--hint); transition: all .15s;
}
.xbtn:hover { background: #fee2e2; border-color: #fca5a5; color: var(--red); }

.prog-wrap { flex: 1; display: flex; flex-direction: column; gap: 4px; min-width: 0; }
.prog-meta { display: flex; justify-content: space-between; font-size: .72rem; color: var(--muted); font-weight: 600; }
.prog-track { height: 10px; background: var(--border); border-radius: 20px; overflow: hidden; }
.prog-fill  { height: 100%; background: var(--green); border-radius: 20px; transition: width .4s; }

.timer-box { display: flex; flex-direction: column; align-items: center; flex-shrink: 0; }
.tlbl { font-size: .68rem; color: var(--hint); font-weight: 600; margin-bottom: 2px; }
.tnum { font-size: 1rem; font-weight: 800; font-family: monospace; color: var(--text); }
.timer-box.danger .tnum { color: var(--red); }

.timer-ring {
  width: 52px; height: 52px; position: relative;
  display: flex; align-items: center; justify-content: center; flex-shrink: 0;
}
/* Hide ring on very small screens */
@media (max-width: 400px) { .timer-ring { display: none; } }

.timer-num { position: absolute; font-size: .72rem; font-weight: 800; color: var(--text); }
.timer-ring.danger .timer-num { color: var(--red); }
.qclock { position: absolute; bottom: -14px; font-size: .6rem; color: var(--hint); font-weight: 600; white-space: nowrap; }

.engine { flex: 1; max-width: 880px; margin: 0 auto; width: 100%; padding: 20px 16px; }
.task   { width: 100%; }

.mod-badge {
  display: inline-flex; align-items: center; gap: 6px;
  background: var(--info-bg); color: var(--info-text);
  border: 1.5px solid var(--info-border); border-radius: 20px;
  padding: 5px 14px; font-size: .78rem; font-weight: 700;
  text-transform: uppercase; letter-spacing: .05em; margin-bottom: 10px;
}
.qnum {
  font-size: .8rem; color: var(--muted); font-weight: 600; margin-bottom: 8px;
  background: var(--pill-bg); display: inline-block; padding: 3px 12px; border-radius: 20px;
}
.tq { font-size: 1.35rem; font-weight: 800; margin-bottom: 22px; line-height: 1.4; color: var(--text); }
@media (max-width: 480px) { .tq { font-size: 1.1rem; } }

/* Vocabulary – 3 cols → 2 */
.vgrid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
@media (max-width: 480px) { .vgrid { grid-template-columns: repeat(2, 1fr); } }

.vt {
  background: var(--surface); border: 2px solid var(--border); border-radius: 12px;
  padding: 14px 10px; font-size: .95rem; font-weight: 600; cursor: pointer;
  transition: all .12s; outline: none; text-align: left; color: var(--text); width: 100%;
}
.vt:hover { background: var(--pill-bg); border-color: var(--hint); }
.vt.sel   { border-color: var(--blue); background: var(--blue-bg); color: var(--blue-text); }

/* Listening */
.ahub { display: flex; flex-direction: column; align-items: center; gap: 22px; }
.spkbtn {
  background: #ff9600; border: none; width: 74px; height: 74px;
  border-radius: 18px; cursor: pointer; box-shadow: 0 5px 0 #cc7800;
  display: flex; align-items: center; justify-content: center;
}
.spkbtn svg      { width: 32px; height: 32px; fill: #fff; }
.spkbtn:disabled { opacity: .4; cursor: not-allowed; }
.rpl-lbl         { font-size: .85rem; color: var(--muted); }

.ta {
  width: 100%; height: 130px; border: 2px solid var(--border); border-radius: 12px;
  padding: 14px; font-size: 1rem; outline: none; resize: none;
  transition: border .2s; font-family: inherit; color: var(--text); background: var(--surface);
}
.ta:focus { border-color: var(--blue); }

/* Grammar */
.cbox { background: var(--surface); border: 2px solid var(--border); border-radius: 16px; padding: 28px; }
@media (max-width: 480px) { .cbox { padding: 16px; } }
.cpara { font-size: 1.1rem; line-height: 2.3; color: var(--muted); }
.cin {
  border: none; border-bottom: 2px solid var(--text);
  background: transparent; font-size: 1.1rem; font-weight: 700;
  color: var(--blue); text-align: center; outline: none;
  padding: 0 3px; font-family: inherit;
}

/* Speaking */
.spkwrap { display: flex; flex-direction: column; align-items: center; gap: 28px; text-align: center; }
.spkquote {
  font-size: 1.25rem; font-weight: 600; line-height: 1.65; max-width: 580px;
  background: var(--pill-bg); border-left: 4px solid var(--blue);
  border-radius: 0 12px 12px 0; padding: 18px 20px;
  text-align: left; font-style: italic; color: var(--text);
}
@media (max-width: 480px) { .spkquote { font-size: 1rem; padding: 14px 16px; } }
.micbtn {
  background: #ff4b4b; border: none; width: 70px; height: 70px;
  border-radius: 50%; cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 5px 0 #bf3838;
}
.micbtn svg  { width: 28px; height: 28px; fill: #fff; }
.micbtn.rec  { animation: msc 1.2s infinite ease-in-out; }
.miclbl      { font-size: .88rem; font-weight: 700; color: var(--muted); }

/* Writing – 2 cols → 1 */
.wrgrid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
@media (max-width: 560px) { .wrgrid { grid-template-columns: 1fr; } }

.imgpanel {
  border: 2px solid var(--border); border-radius: 14px; background: var(--surface);
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  min-height: 180px; gap: 8px;
}
.img-hint { font-size: .72rem; color: var(--hint); }
.wc       { text-align: right; font-size: .8rem; color: var(--muted); margin-top: 5px; }

/* Reading – 2 cols → 1 */
.rdgrid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
@media (max-width: 560px) { .rdgrid { grid-template-columns: 1fr; } }

.passage {
  background: var(--surface); border: 2px solid var(--border); border-radius: 14px;
  padding: 20px; font-size: 1rem; line-height: 1.8; color: var(--muted);
}
.opts { display: flex; flex-direction: column; gap: 8px; }

/* ─── Footer ────────────────────────────────────────────────────────────── */
.footer {
  border-top: 1.5px solid var(--border);
  padding: 14px 16px;
  background: var(--surface);
  position: sticky;
  bottom: 0;
}
.footer-in {
  max-width: 880px; margin: 0 auto;
  display: flex; justify-content: space-between; align-items: center; gap: 10px;
}
.nxt {
  background: var(--green); color: #fff; border: none;
  padding: 13px 44px; border-radius: 13px;
  font-size: .92rem; font-weight: 800; cursor: pointer;
  box-shadow: 0 4px 0 var(--green-d); letter-spacing: .03em;
}
@media (max-width: 380px) { .nxt { padding: 13px 24px; font-size: .82rem; } }
.nxt:active { transform: translateY(3px); box-shadow: none; }
.skip {
  background: none; border: 1.5px solid var(--border); color: var(--muted);
  padding: 13px 22px; border-radius: 13px; font-size: .85rem; font-weight: 600; cursor: pointer;
}
.skip:hover { background: var(--pill-bg); }

/* ─── Summary ───────────────────────────────────────────────────────────── */
.sumwrap { max-width: 700px; margin: 0 auto; padding: 32px 16px; text-align: center; }
.seal {
  width: 68px; height: 68px; background: var(--green); border-radius: 50%;
  display: flex; align-items: center; justify-content: center; margin: 0 auto 18px;
}
.seal svg { width: 36px; height: 36px; fill: #fff; }
.sum-title { font-size: 1.7rem; font-weight: 900; margin-bottom: 6px; color: var(--text); }
.sum-sub   { color: var(--muted); margin-bottom: 18px; }
.sum-sub strong { color: var(--text); }

.ev-card {
  background: var(--surface); border: 2px solid var(--border);
  border-radius: 18px; padding: 24px; margin: 18px auto;
}
.ev-hd {
  font-size: .75rem; font-weight: 800; color: var(--muted);
  letter-spacing: .08em; margin-bottom: 10px;
}
.lvbadge {
  display: inline-block; padding: 7px 22px; border-radius: 24px;
  font-size: 1.1rem; font-weight: 800; margin-bottom: 10px;
}
.adv { background: #dbeafe; color: #1e40af; }
.int { background: #fef3c7; color: #92400e; }
.beg { background: #fee2e2; color: #991b1b; }

.ev-title { font-size: 1.3rem; font-weight: 800; margin-bottom: 8px; color: var(--text); }
.ev-desc  { color: var(--muted); line-height: 1.6; font-size: .9rem; margin-bottom: 16px; }
.srange   {
  background: var(--pill-bg); padding: 10px 16px; border-radius: 10px;
  display: inline-block; font-size: .9rem; font-weight: 600; color: var(--text);
}

/* Score grid – 3 cols → 2 */
.score-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin: 16px 0; }
@media (max-width: 480px) { .score-grid { grid-template-columns: repeat(2, 1fr); } }

.sg     { background: var(--pill-bg); border-radius: 12px; padding: 14px; text-align: center; }
.sg-num { font-size: 1.5rem; font-weight: 900; margin-bottom: 4px; }
.sg-lbl { font-size: .73rem; color: var(--muted); font-weight: 600; }

.home-btn { max-width: 280px; margin: 16px auto 0; display: block; border-radius: 13px; }

/* ─── Animations ────────────────────────────────────────────────────────── */
.fadein-enter-active { animation: fadein .28s ease forwards; }
@keyframes fadein { from{opacity:0;transform:translateX(18px)} to{opacity:1;transform:translateX(0)} }
@keyframes msc    { 50%{transform:scale(1.08)} }
</style>