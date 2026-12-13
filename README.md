
<a href="https://cv.jrompics.de" target="_blank" rel="noopener noreferrer">
  <img src="assets/banner-v2.svg" alt="Jerome Pincus — Design, Development and AI" width="100%" />
</a>

# Hi, I'm Jerome.

**UX & Design · Software Development · Business Informatics · AI**

> Call me a low-budget developer who delivers high-budget results.

<p align="left">
  <a href="https://cv.jrompics.de" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Explore_my_interactive_CV-B50915?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Explore my interactive CV" />
  </a>
  <a href="https://hamburg.jrompics.de" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Next_Stop_Hamburg-174C80?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Next Stop Hamburg" />
  </a>
  <a href="https://panier.jrompics.de" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Mon_Panier-5145E5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Mon Panier" />
  </a>
</p>

I'm studying Business Informatics at HTW Berlin and have a background in visual marketing. I enjoy building digital products that feel personal, useful and a little different.

At the moment, I'm particularly curious about how far I can take an idea with generative AI, a limited budget and the tools I already have. I'm exploring different workflows, from conversational development with ChatGPT to coding agents, local AI tools and AI-generated visual assets.

**Berlin · Open to opportunities in Hamburg · Expected graduation: April 2027**

---

## Exploring the limits of AI-assisted development

My JROM projects are both personal products and practical experiments. Each presents a different kind of challenge: application logic, interactive 3D, character animation or the development of my own creative tools.

Rather than focusing on a single development approach, I experiment with different workflows and increasingly complex requirements to understand what current AI tools are capable of.

I'm interested in what AI helps me achieve quickly, where I need to intervene, and how the effort changes as a project becomes more complex. I also look at debugging, rework, context management, tool usage limits and whether a workflow remains practical on a student budget.

So far, my experience suggests that functional web applications can often be developed surprisingly quickly, while precise animations, consistent characters and complex object interactions require considerably more iteration and manual supervision.

| Project | Main challenge | Status |
| --- | --- | --- |
| <a href="https://cv.jrompics.de" target="_blank" rel="noopener noreferrer">JROM Interactive CV</a> | AI-generated media and responsive character interactions | Public prototype |
| <a href="https://hamburg.jrompics.de" target="_blank" rel="noopener noreferrer">Next Stop Hamburg</a> | Interactive 3D and visual storytelling | Public portfolio |
| <a href="https://panier.jrompics.de" target="_blank" rel="noopener noreferrer">JROM's Panier</a> | Application logic, mobile UX, testing | Live app |
| JROM U95 | Complex scenes and character animation | In development |
| JROM Studio | Local AI workflows and reusable 3D assets | Experimental |

These are informal development experiments, not controlled benchmarks. The projects complement my academic interests without being presented as formal results of my bachelor's thesis.

---

## Selected projects

### JROM Interactive CV

<p align="center">
  <a href="https://cv.jrompics.de">
    <img src="assets/jrom-cv-preview.gif" alt="JROM Interactive CV" width="80%" />
  </a>
</p>


**Can a digital character make a CV feel like a personal interaction?**

This project combines AI-generated character images, short videos and a responsive interface. Instead of simply displaying a résumé, the experience invites visitors to explore my professional background, competencies and projects through interactive choices.

I'm experimenting with how generated visual assets can be integrated into real web interfaces, with particular attention to mouse-driven video scrubbing, facial expressions, smooth transitions and interaction timing.

One of the biggest challenges is maintaining a consistent character across independently generated images and animations. Even small details, such as eye movements, facial expressions or the timing of a transition, can require multiple iterations.

The goal is to create an experience that feels personal and responsive without making visitors wait for animations.

`React` · `TypeScript` · `Vite` · `Canvas` · `AI-generated media`

*Public prototype — the core experience is available, while content and interactions continue to evolve.*

<a href="https://cv.jrompics.de" target="_blank" rel="noopener noreferrer"><strong>Explore my interactive CV ↗</strong></a>

---

### JROM Hamburg — Next Stop Hamburg

**A personal ambition turned into an interactive experience.**

Inspired by my interest in moving to Hamburg, I built a portfolio that takes visitors on a visual journey from Berlin to Hamburg. Rather than relying on a conventional layout, I wanted to communicate my professional story through a changing 3D environment.

The project explores a workflow that combines frontend development, generative AI and creative direction. Its seasonal visual identity adds another challenge: keeping the experience coherent as the environment and colours change.

Compared with a conventional website, this project introduces additional challenges involving camera movement, spatial composition, performance and the coordination of interactive 3D elements.

<img src="assets/jrom-hamburg-journey.gif" alt="The Hamburg portfolio and its changing seasonal environment" width="100%" />

`Vue.js` · `JavaScript` · `Three.js` · `Vite`

<a href="https://hamburg.jrompics.de" target="_blank" rel="noopener noreferrer"><strong>Explore the Hamburg portfolio ↗</strong></a>

---

### JROM's Panier — mon panier.

<table>
  <tr>
    <td width="58%" valign="top">

**A practical application that also helps me learn French.**

I wanted a grocery app that I could actually use in the supermarket, while naturally expanding my French vocabulary. The result is a mobile-first shopping and recipe app with three bilingual modes: French/German, German/French and English/German.

The project explores how conversational AI-assisted development can turn everyday requirements into working software.

The main challenge is getting the logic right: portions, shopping quantities, realistic retail packaging, prices and budgets. I also iterate on the interface based on my own mobile usage.

The app follows a local-first approach, with no account required and JSON export/import for user-controlled backups.

`Vue 3` · `JavaScript` · `Vite` · `PWA` · `Cloudflare Pages`

<a href="https://panier.jrompics.de" target="_blank" rel="noopener noreferrer"><strong>Open the app ↗</strong></a>

<a href="https://github.com/JromPics/jroms-panier" target="_blank" rel="noopener noreferrer">Source code & documentation ↗</a>

    </td>
    <td width="42%" align="center" valign="top">
      <a href="https://panier.jrompics.de" target="_blank" rel="noopener noreferrer">
        <img src="assets/jrom-panier-preview.gif" alt="Mon Panier — Shopping and recipes" width="260" />
      </a>
    </td>
  </tr>
</table>

---

### JROM U95

**An interactive CV inspired by the Berlin underground.**

U95 is my most ambitious 3D portfolio experiment. Visitors explore a virtual subway environment and discover my professional story through the objects and interactions around them.

<img src="assets/jrom-u95-ticket.gif" alt="First-person ticket validation in U95" width="100%" />

<img src="assets/jrom-u95-career-map.gif" alt="Career milestones presented as an interactive subway map" width="100%" />

This is where I've started to encounter more noticeable limits in my AI-assisted workflow.

Precise hand movements, object interactions and consistent character animations require repeated adjustments. Small visual errors can take more iterations to resolve than entire functional features in a simpler application, and tool usage limits become more apparent.

I'm particularly interested in how increasing visual and technical complexity affects the efficiency of AI-assisted development, and at which point alternative workflows or specialised tools become necessary.

`Vue.js` · `Three.js` · `GSAP` · `Vite`

*In development.*

---

### JROM Studio

**What if I could build some of my own creative tools?**

JROM Studio grew out of the challenges I encountered while building U95. I'm experimenting with a local AI-assisted environment for creating, customising and animating reusable 3D characters and assets, ideally without relying on costly subscriptions.

<img src="assets/jrom-studio-glasses.gif" alt="An early glasses interaction in JROM Studio" width="100%" />

<img src="assets/jrom-studio-editing.gif" alt="Experimental character customisation in JROM Studio" width="100%" />

The current results do not yet meet my expectations. Character consistency, animation quality and the transfer of assets into other projects remain challenging.

That is precisely what makes the project interesting: instead of using AI solely to build applications, I'm exploring whether current AI-assisted workflows can also help me develop my own creative and technical tools.

The project allows me to experiment with local models, asset pipelines and different approaches to character generation and animation.

`Python` · `JavaScript` · `Blender` · `Three.js` · `Ollama` · `GLB`

*Experimental prototype; not a finished production tool.*

---

## Research & practical work

My bachelor's thesis at HTW Berlin investigates Vibe Coding in web development using the redesign of the Gäste-Etage Berlin website and its digital enquiry process as a practical case.

I'm interested in the relationship between human–AI collaboration, development effort, software quality and user experience.

My personal projects give me additional opportunities to explore these topics outside the formal scope of the thesis, particularly through different development workflows and levels of technical complexity.

---

## Skills & tools

| Area | Technologies and methods |
| --- | --- |
| Design & UX | Figma, Adobe XD, wireframes, prototyping, responsive design |
| Web development | Vue.js, React, TypeScript, JavaScript, HTML, CSS, Vite |
| Programming | Python, Java, PHP |
| Interactive 3D | Three.js, Blender, GSAP |
| Generative AI | ChatGPT, coding agents, Ollama, AI-generated media |
| Processes & data | BPMN, databases, data visualisation, process analysis |
| IT & Cybersecurity | IT support, network diagnostics, Linux, Kali Linux |
| Development workflows | Git, GitHub, PowerShell, Cloudflare Pages |

---

## My development philosophy

**Stay curious. Build things. Question the results. Keep improving.**

I don't expect AI to solve every problem. I'm interested in understanding where it creates real value, where human judgement remains essential and how different tools can work together.

For me, development is not just about producing code. It's about turning ideas into meaningful experiences, learning through experimentation and continuously improving the result.

---

Some repositories are private while I continue developing them. Public source code and demos are linked where available.

**Jerome Pincus**

<p>
  <a href="https://cv.jrompics.de" target="_blank" rel="noopener noreferrer">Interactive CV ↗</a>
  ·
  <a href="https://hamburg.jrompics.de" target="_blank" rel="noopener noreferrer">Hamburg portfolio ↗</a>
  ·
  <a href="https://panier.jrompics.de" target="_blank" rel="noopener noreferrer">Mon Panier ↗</a>
  ·
  <a href="https://github.com/JromPics" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
</p>
