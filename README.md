(Stellar) SkillLink Decentralized Skill Learning Platform 

SkillLink is a web application built on the Stellar blockchain that connects individuals who want to learn construction and hand skills with verified companies and training centers.

It ensures trust, transparency, and accessibility by allowing only authenticated providers to list their services while enabling users to discover, compare, and enroll in skill training programs.

🚀 Features
✅ Company Registration & Verification
🔍 Skill-Based Search (plumbing, carpentry, welding, etc.)
📍 Location-Based Filtering
⭐ Ratings & Reviews System
💳 Blockchain-based Payments (via Stellar)
🧾 Transparent Enrollment Records
🔐 Trust via On-chain Verification
🧱 Tech Stack

Frontend

React / Next.js
Tailwind CSS

Backend

Node.js + Express
MongoDB / PostgreSQL

Blockchain Layer

Stellar SDK
Soroban Smart Contracts
🏗️ Project Architecture
skilllink/
│
├── client/                  # Frontend (React / Next.js)
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── services/
│
├── server/                  # Backend API
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   └── services/
│
├── blockchain/              # Stellar + Smart Contracts
│   ├── contracts/
│   ├── scripts/
│   └── utils/
│
├── docs/                    # Documentation
│
├── .env
├── package.json
└── README.md
🔗 System Flow
Company Registration
Company submits details
Admin verifies authenticity
Status stored (on-chain or backend)
User Discovery
Users search by:
Skill
Location
Price
Rating
Enrollment
User selects a company
Pays via Stellar wallet
Enrollment recorded on-chain
Trust Layer
Verified companies flagged
Reviews + ratings stored
🧩 Smart Contract Concept (Soroban)

Example: Enrollment contract logic

// Soroban Smart Contract (Rust)

#![no_std]
use soroban_sdk::{contractimpl, Env, Address, Symbol};

pub struct EnrollmentContract;

#[contractimpl]
impl EnrollmentContract {

    pub fn enroll(env: Env, user: Address, company: Address, skill: Symbol) {
        let key = (user.clone(), company.clone(), skill.clone());
        env.storage().set(&key, &true);
    }

    pub fn is_enrolled(env: Env, user: Address, company: Address, skill: Symbol) -> bool {
        let key = (user, company, skill);
        env.storage().get(&key).unwrap_or(false)
    }
}
🌐 Backend Example (Node.js)
// Register Company

app.post('/api/company/register', async (req, res) => {
  const { name, skills, location } = req.body;

  const company = await Company.create({
    name,
    skills,
    location,
    verified: false,
  });

  res.json({ message: "Company registered, pending verification", company });
});
🎯 Future Enhancements
📱 Mobile App (React Native)
🪪 Decentralized Identity (DID)
🤖 AI-based Skill Recommendations
🎓 Certification NFTs
💬 Messaging system between users & companies
⚙️ Installation
# Clone repo
git clone https://github.com/yourusername/skilllink.git

# Install dependencies
cd skilllink
npm install

# Run backend
cd server
npm run dev

# Run frontend
cd client
npm run dev
🔐 Environment Variables
STELLAR_NETWORK=TESTNET
STELLAR_SECRET_KEY=your_secret
DATABASE_URL=your_db_url
JWT_SECRET=your_secret
🤝 Contribution

Contributions are welcome!

Fork the repo
Create a feature branch
Commit changes
Open a PR
📄 License

MIT License
