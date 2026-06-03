# 💇 HairStylist Grader · 发型师段位测评

AI-powered hairstylist skill assessment tool. Upload work photos, get scored across 6 professional dimensions, and receive a tier rating (S/A/B/C/D/E) with actionable improvement tips.

## 🎯 The 6-Tier System

| Tier | Level | Score |
|------|-------|-------|
| 👑 S | Master · 殿堂级 | 90+ |
| ⭐ A | Senior Director · 资深总监 | 78+ |
| 💎 B | Senior Designer · 高级设计师 | 62+ |
| 🔧 C | Mid-Level Stylist · 中级技师 | 45+ |
| 📖 D | Junior Stylist · 初级技师 | 28+ |
| 🌱 E | Apprentice · 学徒助理 | 0+ |

## 📐 6 Scoring Dimensions

| Dimension | Weight | Description |
|-----------|--------|-------------|
| 形状与轮廓 | 20% | Overall silhouette precision |
| 纹理与层次 | 18% | Texture transition & layering |
| 比例与平衡 | 18% | Proportion to head/face shape |
| 细节处理 | 16% | Hairline & edge refinement |
| 风格与创意 | 14% | Fashion sense & creativity |
| 技术难度 | 14% | Technique complexity |

## 🚀 Usage

1. Open `index.html` in any browser
2. Drag & drop or browse to upload work photos
3. Click **开始测评** to analyze
4. View your tier rating, dimensional scores, and improvement tips

**Zero dependencies. No server needed. Works offline.**

## 🔌 API Integration

Currently uses a client-side scoring algorithm for demo purposes. To connect a real AI:

```javascript
// Replace analyze() with API call:
const response = await fetch('https://api.openai.com/v1/chat/completions', {
  headers: { 'Authorization': 'Bearer YOUR_KEY' },
  body: JSON.stringify({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: 'Analyze this hairstyle...' }]
  })
});
```

## 📸 Screenshots

Open `index.html` to see the full UI with tier badges, upload zone, and result cards.

## 📄 License

MIT — free to use, modify, and distribute.

---

Built for hairstylists who want to benchmark their craft.
