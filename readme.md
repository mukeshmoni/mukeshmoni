
# 👋 Hi, I'm Mukesh babu

### .NET Developer | Full Stack Developer | Aspiring AI Engineer

I build practical software applications, work with backend systems and databases, and explore ways to integrate AI into real-world applications.

Currently working with .NET development and application support while expanding my skills in Python, Machine Learning, and AI Engineering.

---

## 🚀 About Me

- 💻 Hands-on experience in C# and .NET development.
- 🔧 Application Support and production troubleshooting.
- 🗄️ SQL Server, SQL queries, and stored procedures.
- 🌐 Exploring React and TypeScript.
- 🐍 Learning Python through practical projects.
- 🤖 Exploring Artificial Intelligence, Machine Learning, and Generative AI.
- 🎯 Goal: Become a Full Stack Engineer with AI Engineering expertise.

---

## 🛠️ Tech Stack

### Backend
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

### Database & Tools
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

### Python & AI — Currently Learning
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-102230?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative_AI-412991?style=for-the-badge)

---

## 💼 Featured Projects

### 🧾 [AI Invoice Management System](https://github.com/mukeshmoni/ai-invoicr-managent)

**Python | PDF Processing | OCR | Data Validation**

An invoice processing automation project that extracts information from text-based and scanned PDF invoices.

**Key Features**
- Extract text from PDF invoices.
- Process scanned invoices using OCR.
- Extract invoice number, date, vendor, and amount.
- Validate extracted information.
- Categorize invoices by vendor.
- Generate structured CSV reports.

**Technologies:** Python, pdfplumber, pdf2image, pytesseract, Pillow.

---

## 🚧 Projects in Progress

### 🍽️ Sai Catering — Full Stack Application

A catering management platform designed to simplify customer ordering and business operations.

**Technology Stack**
- Frontend: React, TanStack Start
- Backend: ASP.NET Core Web API
- Database: SQL Server

**Planned Features**
- OTP-based customer login.
- Online order management.
- Admin dashboard.
- Email and WhatsApp notifications.
- Billing and analytics.
- Inventory management.
- Staff attendance and wage management.

---

## 📚 Currently Learning

- Python programming fundamentals.
- Data Science and data analysis.
- Machine Learning algorithms.
- Generative AI and LLM applications.
- REST API development and integration.
- Full-stack application architecture.

---

## 📊 GitHub Statistics

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=mukeshmoni&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mukeshmoni&layout=compact&theme=tokyonight&hide_border=true" alt="Most Used Languages" />
</p>

---

## 🎯 My Goals

- Build production-ready full-stack applications.
- Strengthen backend and database development.
- Develop practical Python projects.
- Learn Machine Learning and AI Engineering.
- Build and deploy AI-powered applications.
- Maintain a strong GitHub portfolio.

---

## 🤝 Connect With Me

- GitHub: [@mukeshmoni](https://github.com/mukeshmoni)

---



<section id="github-projects">
  <h2>🚀 My GitHub Projects</h2>
  <div id="repo-list">Loading projects...</div>
</section>

<script>
const username = "mukeshmoni";

async function loadRepositories() {
  const container = document.getElementById("repo-list");

  try {
    const response = await fetch(
      `https://api.github.com/users/${username}/repos?per_page=100&sort=updated`
    );

    if (!response.ok) {
      throw new Error("Unable to fetch repositories");
    }

    const repositories = await response.json();

    const originalRepos = repositories
      .filter(repo => !repo.fork)
      .sort((a, b) =>
        new Date(b.updated_at) - new Date(a.updated_at)
      );

    container.innerHTML = originalRepos.map(repo => `
      <article class="repo-card">
        <h3>
          <a href="${repo.html_url}" target="_blank"
             rel="noopener noreferrer">
            ${repo.name}
          </a>
        </h3>

        <p>${repo.description || "Description not added yet."}</p>

        <p>
          Language: ${repo.language || "Not specified"} |
          ⭐ ${repo.stargazers_count} |
          🍴 ${repo.forks_count}
        </p>
      </article>
    `).join("");

  } catch (error) {
    container.textContent = error.message;
  }
}

loadRepositories();
</script>

<p align="center">
  <i>"Learn continuously. Build practically. Solve real-world problems."</i>
</p>
