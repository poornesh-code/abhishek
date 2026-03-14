// ============================================================
// server.js — Ultimate 3D AI Quiz System Backend
// Node.js + Express + Socket.io + OpenAI
// ============================================================

require("dotenv").config();
const express = require("express");
const fs = require("fs");
const path = require("path");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);
const io = new Server(server);

// ─── Middleware ───────────────────────────────────────────────
app.use(express.json());
app.use(express.static(path.join(__dirname, "public")));

// ─── Database paths ───────────────────────────────────────────
const DB_PATH = path.join(__dirname, "data", "leaderboard.json");
const QUESTIONS_PATH = path.join(__dirname, "data", "questions.json");

// ─── Helpers ──────────────────────────────────────────────────
function readDB(filePath) {
  try {
    if (!fs.existsSync(filePath)) return [];
    const raw = fs.readFileSync(filePath, "utf8");
    return JSON.parse(raw) || [];
  } catch {
    return [];
  }
}

function writeDB(filePath, data) {
  fs.writeFileSync(filePath, JSON.stringify(data, null, 2));
}

// ─── Leaderboard Routes ───────────────────────────────────────

// GET top 20 scores
app.get("/leaderboard", (req, res) => {
  const data = readDB(DB_PATH);
  const sorted = data.sort((a, b) => b.score - a.score).slice(0, 20);
  res.json(sorted);
});

// POST new score
app.post("/score", (req, res) => {
  const { name, score, category, time, streak } = req.body;
  if (!name || score === undefined) {
    return res.status(400).json({ error: "name and score are required" });
  }
  const data = readDB(DB_PATH);
  const entry = {
    id: Date.now(),
    name: String(name).slice(0, 30),
    score: Number(score),
    category: category || "General",
    time: time || 0,
    streak: streak || 0,
    date: new Date().toISOString()
  };
  data.push(entry);
  writeDB(DB_PATH, data);
  // broadcast live update to all clients
  io.emit("newScore", entry);
  res.json({ success: true, entry });
});

// GET leaderboard stats for analytics dashboard
app.get("/stats", (req, res) => {
  const data = readDB(DB_PATH);
  if (!data.length) return res.json({ total: 0, avg: 0, categories: {}, topStreak: 0 });

  const total = data.length;
  const avg = Math.round(data.reduce((s, e) => s + e.score, 0) / total);
  const categories = {};
  let topStreak = 0;

  data.forEach(e => {
    categories[e.category] = (categories[e.category] || 0) + 1;
    if (e.streak > topStreak) topStreak = e.streak;
  });

  res.json({ total, avg, categories, topStreak, entries: data.slice(-50) });
});

// ─── AI Question Generator Routes ─────────────────────────────

// Fallback question bank (used when no OpenAI key)
const FALLBACK_QUESTIONS = {
  "Computer Science": [
    { q: "What does CPU stand for?", options: ["Central Processing Unit", "Core Processing Utility", "Central Program Unit", "Core Program Utility"], answer: 0, difficulty: "Easy" },
    { q: "Which data structure uses LIFO order?", options: ["Queue", "Stack", "Linked List", "Tree"], answer: 1, difficulty: "Easy" },
    { q: "What is the time complexity of binary search?", options: ["O(n)", "O(n²)", "O(log n)", "O(1)"], answer: 2, difficulty: "Medium" },
    { q: "Which sorting algorithm has best average case O(n log n)?", options: ["Bubble Sort", "Insertion Sort", "Merge Sort", "Selection Sort"], answer: 2, difficulty: "Medium" },
    { q: "What does SQL stand for?", options: ["Structured Query Language", "Simple Query Logic", "System Query Language", "Structured Question Logic"], answer: 0, difficulty: "Easy" },
    { q: "What is a deadlock in OS?", options: ["System crash", "Infinite loop", "Two processes waiting for each other indefinitely", "Memory overflow"], answer: 2, difficulty: "Hard" },
    { q: "Which layer handles IP addressing in OSI model?", options: ["Transport", "Network", "Data Link", "Session"], answer: 1, difficulty: "Medium" },
    { q: "What is polymorphism in OOP?", options: ["Multiple inheritance", "One name, many forms", "Hiding data", "Reusing code"], answer: 1, difficulty: "Medium" },
    { q: "What does RAM stand for?", options: ["Read Access Memory", "Random Access Memory", "Rapid Action Memory", "Read Action Module"], answer: 1, difficulty: "Easy" },
    { q: "Which algorithm is used in Dijkstra's shortest path?", options: ["Dynamic Programming", "Greedy", "Divide & Conquer", "Backtracking"], answer: 1, difficulty: "Hard" }
  ],
  "Mathematics": [
    { q: "What is the derivative of sin(x)?", options: ["cos(x)", "-cos(x)", "tan(x)", "-sin(x)"], answer: 0, difficulty: "Medium" },
    { q: "What is 2^10?", options: ["512", "1024", "2048", "256"], answer: 1, difficulty: "Easy" },
    { q: "What is the value of π (pi) to 2 decimal places?", options: ["3.12", "3.14", "3.16", "3.18"], answer: 1, difficulty: "Easy" },
    { q: "What is the integral of 1/x?", options: ["x²", "ln(x)", "e^x", "1/x²"], answer: 1, difficulty: "Medium" },
    { q: "What is the Pythagorean theorem?", options: ["a+b=c", "a²+b²=c²", "a²-b²=c", "ab=c²"], answer: 1, difficulty: "Easy" },
    { q: "What is the determinant of a 2x2 matrix [[a,b],[c,d]]?", options: ["ac-bd", "ab-cd", "ad-bc", "a+d"], answer: 2, difficulty: "Medium" },
    { q: "What is e (Euler's number) approximately?", options: ["2.718", "3.141", "1.618", "1.414"], answer: 0, difficulty: "Easy" },
    { q: "What is the sum of angles in a triangle?", options: ["90°", "270°", "180°", "360°"], answer: 2, difficulty: "Easy" },
    { q: "What is the limit of sin(x)/x as x→0?", options: ["0", "∞", "undefined", "1"], answer: 3, difficulty: "Hard" },
    { q: "What is a prime number?", options: ["Divisible by 2", "Has exactly 2 factors", "Odd number", "Multiple of 3"], answer: 1, difficulty: "Easy" }
  ],
  "General Knowledge": [
    { q: "What is the capital of France?", options: ["London", "Berlin", "Paris", "Madrid"], answer: 2, difficulty: "Easy" },
    { q: "How many planets are in our solar system?", options: ["7", "8", "9", "10"], answer: 1, difficulty: "Easy" },
    { q: "What is the chemical symbol for gold?", options: ["Go", "Gd", "Au", "Ag"], answer: 2, difficulty: "Medium" },
    { q: "Who wrote Romeo and Juliet?", options: ["Charles Dickens", "William Shakespeare", "Jane Austen", "Mark Twain"], answer: 1, difficulty: "Easy" },
    { q: "What year did World War II end?", options: ["1943", "1944", "1945", "1946"], answer: 2, difficulty: "Medium" },
    { q: "What is the largest ocean?", options: ["Atlantic", "Indian", "Arctic", "Pacific"], answer: 3, difficulty: "Easy" },
    { q: "What is the speed of light in km/s?", options: ["200,000", "300,000", "400,000", "500,000"], answer: 1, difficulty: "Medium" },
    { q: "What element has atomic number 1?", options: ["Helium", "Oxygen", "Hydrogen", "Carbon"], answer: 2, difficulty: "Easy" },
    { q: "Which country has the most natural lakes?", options: ["USA", "Russia", "China", "Canada"], answer: 3, difficulty: "Hard" },
    { q: "What is the hardest natural substance?", options: ["Gold", "Iron", "Diamond", "Platinum"], answer: 2, difficulty: "Easy" }
  ]
};

// GET questions — uses OpenAI if key exists, else fallback
app.get("/api/questions", async (req, res) => {
  const category = req.query.category || "Computer Science";
  const count = Math.min(parseInt(req.query.count) || 10, 15);

  // Use fallback if no API key
  if (!process.env.OPENAI_API_KEY || process.env.OPENAI_API_KEY === "your_openai_api_key_here") {
    const pool = FALLBACK_QUESTIONS[category] || FALLBACK_QUESTIONS["General Knowledge"];
    const shuffled = pool.sort(() => Math.random() - 0.5).slice(0, count);
    return res.json({ source: "fallback", questions: shuffled });
  }

  try {
    const { OpenAI } = require("openai");
    const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

    const prompt = `Generate ${count} multiple choice quiz questions about ${category}.
    Return ONLY a valid JSON array. Each object must have:
    - "q": question string
    - "options": array of exactly 4 strings
    - "answer": index (0-3) of correct option
    - "difficulty": "Easy", "Medium", or "Hard"
    No extra text, just the JSON array.`;

    const completion = await openai.chat.completions.create({
      model: "gpt-4o-mini",
      messages: [{ role: "user", content: prompt }],
      temperature: 0.7,
      max_tokens: 2000
    });

    const text = completion.choices[0].message.content.trim();
    const questions = JSON.parse(text);
    res.json({ source: "openai", questions });
  } catch (err) {
    console.error("OpenAI error:", err.message);
    const pool = FALLBACK_QUESTIONS[category] || FALLBACK_QUESTIONS["General Knowledge"];
    res.json({ source: "fallback", questions: pool.slice(0, count) });
  }
});

// ─── Socket.io — Live Leaderboard ─────────────────────────────
io.on("connection", (socket) => {
  console.log("Client connected:", socket.id);
  // send current leaderboard on connect
  const data = readDB(DB_PATH).sort((a, b) => b.score - a.score).slice(0, 20);
  socket.emit("leaderboardInit", data);

  socket.on("disconnect", () => {
    console.log("Client disconnected:", socket.id);
  });
});

// ─── Serve pages ──────────────────────────────────────────────
app.get("/", (req, res) => res.sendFile(path.join(__dirname, "public", "index.html")));
app.get("/quiz", (req, res) => res.sendFile(path.join(__dirname, "public", "quiz.html")));
app.get("/dashboard", (req, res) => res.sendFile(path.join(__dirname, "public", "dashboard.html")));
app.get("/leaderboard-page", (req, res) => res.sendFile(path.join(__dirname, "public", "leaderboard.html")));

// ─── Start Server ─────────────────────────────────────────────
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`
  ╔══════════════════════════════════════╗
  ║   🚀 Ultimate 3D AI Quiz System      ║
  ║   Server running on port ${PORT}        ║
  ║   Open: http://localhost:${PORT}        ║
  ╚══════════════════════════════════════╝
  `);
});
