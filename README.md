<!-- README.md -->

<div align="center">

# Welcome to my GitHub!

![Typing SVG](https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=26&duration=3000&pause=1000&color=00C3FF&center=true&vCenter=true&width=600&lines=Ingrid+Valverde;Data+Engineer+%7C+Data+Scientist;Turning+data+into+intelligence+✨)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ingrid-valverde-3a60bb1b5)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/val2021-svg)
[![Email](https://img.shields.io/badge/Email-contact.ingridzr%40gmail.com-red?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact.ingridzr@gmail.com)
[![Arxiv](https://img.shields.io/badge/Research-ECML%20PKDD%202024-9cf?style=for-the-badge&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.05443)

</div>

---

## 🚀 About Me

- Graduated from **École CentraleSupélec** (M.Eng.), **Université Paris-Saclay** (M.Sc.) and **State University of Campinas** (B.Eng.).
- Fluent in 🇬🇧 English, 🇫🇷 French, 🇧🇷 Portuguese, and 🇪🇸 Spanish.  
- I love merging **creativity, science, and systems thinking** to solve real-world problems with data.  

---

## 🧩 My Digital DNA

```sql
-- Hi, I'm Ingrid — expressed as SQL.
-- Dialect: PostgreSQL-ish (but readable everywhere).

-- ─────────────────────────────────────────────────────────────
-- 1) Core profile
-- ─────────────────────────────────────────────────────────────
CREATE TABLE person (
  id            SERIAL PRIMARY KEY,
  full_name     TEXT        NOT NULL CHECK (length(full_name) > 1),
  origin        TEXT        NOT NULL,
  current_city  TEXT        NOT NULL,
  mission       TEXT        NOT NULL,
  curiosity     INT         NOT NULL CHECK (curiosity BETWEEN 1 AND 10),
  creativity    INT         NOT NULL CHECK (creativity BETWEEN 1 AND 10)
);

INSERT INTO person (full_name, origin, current_city, mission, curiosity, creativity)
VALUES
('Ingrid Valverde', 'Brazil 🇧🇷', 'Luxembourg 🇱🇺', 'Turning data into intelligence', 10, 10);
```

---
## ⚙️ Tech Stack
<p align="center"> <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,aws,gcp,azure,docker,git,html,js,mysql,mongodb,linux,tableau" /> </p>

---
*“Data is not just numbers — it’s the language of stories waiting to be told.”*
