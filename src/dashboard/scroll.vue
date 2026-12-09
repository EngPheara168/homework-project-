<script setup>
const sections = [
  {
    number: '01',
    label: 'Discover',
    title: 'Ideas that move the world forward',
    text: 'Explore thoughtful stories, fresh perspectives, and inspiring work from creators around the world.',
  },
  {
    number: '02',
    label: 'Create',
    title: 'Turn every idea into something meaningful',
    text: 'A simple space to plan, experiment, and bring your next great project to life.',
  },
  {
    number: '03',
    label: 'Share',
    title: 'Connect with people who care',
    text: 'Build an audience, start conversations, and share your work with a community that listens.',
  },
]
</script>

<template>
  <main class="scroll-page">
    <header class="navbar">
      <a class="brand" href="#" aria-label="NUBB home">
        <span>N</span>
        <strong>NUBB</strong>
      </a>

      <nav aria-label="Main navigation">
        <a href="#discover">Discover</a>
        <a href="#create">Create</a>
        <a href="#share">Share</a>
      </nav>

      <a class="contact" href="#share">Get started</a>
    </header>

    <section id="discover" class="hero">
      <div class="hero-copy">
        <p class="eyebrow">Stories worth exploring</p>
        <h1>Make room for<br />something <em>new.</em></h1>
        <p class="intro">
          A curated collection of ideas, experiences, and people shaping what comes next.
        </p>
        <a class="primary-button" href="#create">Start exploring <span>↓</span></a>
      </div>

      <div class="hero-art" aria-label="Abstract decorative artwork">
        <div class="orb orb-one"></div>
        <div class="orb orb-two"></div>
        <div class="orb orb-three"></div>
        <div class="art-card">
          <span>New stories</span>
          <strong>Every day</strong>
        </div>
      </div>
    </section>

    <section
      v-for="(section, index) in sections"
      :id="index === 0 ? 'discover-details' : section.label.toLowerCase()"
      :key="section.number"
      class="story"
      :class="{ reverse: index === 1 }"
    >
      <div class="story-number">{{ section.number }}</div>
      <div class="story-copy">
        <p class="eyebrow">{{ section.label }}</p>
        <h2>{{ section.title }}</h2>
        <p>{{ section.text }}</p>
      </div>
      <div class="story-art">
        <div class="shape"></div>
      </div>
    </section>
  </main>
</template>

<style scoped>
.scroll-page {
  min-height: 100vh;
  overflow-x: hidden;
  background: #f7f5ef;
  color: #19202a;
  font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  scroll-behavior: smooth;
}

.navbar {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 10;
  width: 100%;
  height: 82px;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  padding: 0 clamp(24px, 6vw, 88px);
}

.brand {
  display: flex;
  align-items: center;
  gap: 9px;
  color: #19202a;
  text-decoration: none;
  letter-spacing: 0.08em;
}

.brand span {
  width: 38px;
  height: 38px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #19202a;
  color: #fff;
  letter-spacing: 0;
}

.navbar nav {
  display: flex;
  gap: 32px;
}

.navbar nav a,
.contact {
  color: #4d5562;
  font-size: 14px;
  font-weight: 700;
  text-decoration: none;
}

.contact {
  justify-self: end;
  padding: 10px 16px;
  border: 1px solid #d7d3c9;
  border-radius: 999px;
  color: #19202a;
}

.hero,
.story {
  min-height: 100vh;
  display: grid;
  align-items: center;
  padding: 100px clamp(24px, 8vw, 120px) 70px;
}

.hero {
  grid-template-columns: 1.05fr 0.95fr;
  background:
    linear-gradient(135deg, rgba(255, 255, 255, 0.7), transparent 60%),
    #f7f5ef;
}

.hero-copy {
  position: relative;
  z-index: 2;
  max-width: 650px;
}

.eyebrow {
  margin-bottom: 18px;
  color: #d65f43;
  font-size: 12px;
  font-weight: 900;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

.hero h1 {
  max-width: 720px;
  color: #19202a;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(58px, 8vw, 112px);
  font-weight: 400;
  line-height: 0.92;
  letter-spacing: -0.055em;
}

.hero h1 em {
  color: #d65f43;
  font-weight: 400;
}

.intro {
  max-width: 500px;
  margin: 30px 0;
  color: #687080;
  font-size: clamp(16px, 1.5vw, 20px);
  line-height: 1.7;
}

.primary-button {
  display: inline-flex;
  align-items: center;
  gap: 18px;
  padding: 15px 20px;
  border-radius: 999px;
  background: #19202a;
  color: #fff;
  font-size: 14px;
  font-weight: 800;
  text-decoration: none;
}

.primary-button span {
  width: 24px;
  height: 24px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #d65f43;
}

.hero-art {
  position: relative;
  min-height: 540px;
}

.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(1px);
}

.orb-one {
  width: 390px;
  height: 390px;
  right: 0;
  bottom: 25px;
  background: #efb3a1;
}

.orb-two {
  width: 240px;
  height: 240px;
  right: 220px;
  top: 40px;
  background: #d6d5b8;
  mix-blend-mode: multiply;
}

.orb-three {
  width: 170px;
  height: 170px;
  right: 20px;
  top: 50px;
  background: #6c7d73;
  mix-blend-mode: multiply;
}

.art-card {
  position: absolute;
  right: 58px;
  bottom: 78px;
  width: 180px;
  aspect-ratio: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  border: 1px solid rgba(255, 255, 255, 0.55);
  border-radius: 50%;
  background: rgba(25, 32, 42, 0.92);
  color: #fff;
  transform: rotate(-8deg);
}

.art-card span {
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

.art-card strong {
  font-family: Georgia, "Times New Roman", serif;
  font-size: 26px;
}

.story {
  grid-template-columns: 80px 1fr 0.9fr;
  gap: 40px;
  border-top: 1px solid #e4e0d6;
}

.story.reverse {
  grid-template-columns: 80px 0.9fr 1fr;
  background: #ede9de;
}

.story.reverse .story-copy {
  order: 2;
}

.story.reverse .story-art {
  order: 1;
}

.story-number {
  align-self: start;
  margin-top: 8px;
  color: #a3a69d;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 18px;
}

.story-copy {
  max-width: 540px;
}

.story-copy h2 {
  margin-bottom: 22px;
  font-family: Georgia, "Times New Roman", serif;
  font-size: clamp(42px, 5vw, 72px);
  font-weight: 400;
  line-height: 1;
  letter-spacing: -0.04em;
}

.story-copy > p:last-child {
  max-width: 460px;
  color: #687080;
  font-size: 18px;
  line-height: 1.75;
}

.story-art {
  height: min(58vh, 520px);
  display: grid;
  place-items: center;
  border-radius: 50% 50% 16px 16px;
  background: #b6c8bd;
}

.shape {
  width: 42%;
  aspect-ratio: 1;
  border: 18px solid #f7f5ef;
  border-radius: 50%;
  box-shadow: 40px 20px 0 #d65f43;
}

.story:nth-of-type(3) .story-art {
  background: #d9b39d;
}

.story:nth-of-type(4) .story-art {
  background: #aeb7cc;
}

@media (max-width: 900px) {
  .navbar {
    grid-template-columns: 1fr auto;
  }

  .navbar nav {
    display: none;
  }

  .hero {
    grid-template-columns: 1fr;
    padding-top: 150px;
  }

  .hero-art {
    min-height: 420px;
  }

  .orb-one {
    width: 320px;
    height: 320px;
  }

  .orb-two {
    right: 180px;
  }

  .story,
  .story.reverse {
    grid-template-columns: 44px 1fr;
  }

  .story-art,
  .story.reverse .story-art {
    grid-column: 2;
    width: 100%;
  }

  .story.reverse .story-copy,
  .story.reverse .story-art {
    order: initial;
  }
}

@media (max-width: 560px) {
  .navbar {
    height: 70px;
  }

  .contact {
    padding: 8px 12px;
  }

  .hero {
    padding-top: 120px;
  }

  .hero h1 {
    font-size: 52px;
  }

  .hero-art {
    min-height: 330px;
  }

  .orb-one {
    width: 250px;
    height: 250px;
  }

  .orb-two {
    width: 170px;
    height: 170px;
    right: 130px;
  }

  .orb-three {
    width: 120px;
    height: 120px;
  }

  .art-card {
    right: 38px;
    bottom: 52px;
    width: 140px;
  }

  .story,
  .story.reverse {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .story-number,
  .story-art,
  .story.reverse .story-art {
    grid-column: 1;
  }

  .story-art {
    height: 380px;
  }
}
</style>