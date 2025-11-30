# Musically on Solana

A Musical.ly-inspired social video platform built on the Solana blockchain where creators can upload short-form video content and earn real cryptocurrency through tips.

![Musically Logo](https://img.shields.io/badge/Solana-Powered-9945FF?style=for-the-badge&logo=solana&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

## Overview

Musically on Solana brings the short-form video experience of Musical.ly/TikTok to Web3, enabling creators to:
- Upload and share short-form video content
- Receive real SOL tips directly to their wallets
- Build a following and track analytics
- Participate in viral challenges
- Discover trending music for their videos

## Features

### Core Features
- **Full-Screen Video Feed** - TikTok-style vertical scrolling video experience
- **Real Solana Tipping** - Send and receive SOL tips with real blockchain transactions
- **Wallet Integration** - Native support for Phantom, Solflare, and Backpack wallets
- **Creator Analytics** - Track views, likes, tips, and earnings
- **Music Library** - Browse 200+ trending tracks across multiple genres

### Social Features
- **Like & Comment** - Engage with creators' content
- **Follow System** - Build your audience and follow favorite creators
- **Profile Customization** - Custom profile pictures and banner images
- **Challenges** - Participate in trending hashtag challenges

### Video Features
- **Video Upload** - Upload videos up to 100MB
- **In-Browser Recording** - Record videos directly with music sync
- **Auto-Play Feed** - Seamless video playback experience
- **Categories** - Browse by Dance, Lip-Sync, Comedy, and more

## Tech Stack

### Frontend
- **React 18** with Vite for fast development
- **TypeScript** for type safety
- **Tailwind CSS** + **shadcn/ui** for styling
- **TanStack Query** for data fetching
- **Wouter** for routing
- **@solana/web3.js** for blockchain interaction

### Backend
- **Express.js** REST API
- **PostgreSQL** (Neon) with **Drizzle ORM**
- **Replit Auth** (OIDC) for authentication
- **Google Cloud Storage** for media files

### Blockchain
- **Solana Mainnet** for real transactions
- Native wallet adapters for Phantom, Solflare, Backpack

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL database
- Solana wallet (Phantom, Solflare, or Backpack)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/musically-solana.git
cd musically-solana
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
```

4. **Push database schema**
```bash
npm run db:push
```

5. **Start the development server**
```bash
npm run dev
```

The application will be available at `http://localhost:5000`

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `DATABASE_URL` | PostgreSQL connection string | Yes |
| `SESSION_SECRET` | Session encryption key | Yes |
| `REPLIT_DOMAINS` | Allowed domains for auth | Yes |
| `PUBLIC_OBJECT_SEARCH_PATHS` | Object storage public paths | Yes |
| `PRIVATE_OBJECT_DIR` | Object storage private directory | Yes |
| `DEFAULT_OBJECT_STORAGE_BUCKET_ID` | Object storage bucket ID | Yes |

## API Reference

### Authentication
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/login` | GET | Initiate authentication |
| `/api/callback` | GET | Auth callback handler |
| `/api/logout` | GET | End user session |
| `/api/auth/user` | GET | Get current user |

### Users
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/users/:userId` | GET | Get user profile |
| `/api/users/me` | PATCH | Update current user |
| `/api/users/:userId/videos` | GET | Get user's videos |
| `/api/users/:userId/follow` | POST | Toggle follow |

### Videos
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/videos` | GET | List videos (with category filter) |
| `/api/videos/trending` | GET | Get trending videos |
| `/api/videos/search` | GET | Search videos |
| `/api/videos/:videoId` | GET | Get single video |
| `/api/videos` | POST | Upload new video |
| `/api/videos/:videoId/like` | POST | Toggle like |
| `/api/videos/:videoId/comments` | GET | Get comments |
| `/api/videos/:videoId/comments` | POST | Add comment |

### Tips (Solana)
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/tips` | POST | Create tip (with transaction signature) |

### Music
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/music` | GET | List all tracks |
| `/api/music/trending` | GET | Get trending tracks |
| `/api/music/featured` | GET | Get featured tracks |
| `/api/music/search` | GET | Search tracks |
| `/api/music/favorites` | GET | Get user favorites |
| `/api/music/:trackId/favorite` | POST | Toggle favorite |

### Analytics
| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/analytics/overview` | GET | Creator earnings overview |
| `/api/analytics/earnings` | GET | Video earnings data |
| `/api/analytics/engagement` | GET | Engagement over time |
| `/api/analytics/tips` | GET | Recent tips received |

## Database Schema

### Core Tables

```
users
├── id (varchar, primary key)
├── email (varchar)
├── username (varchar)
├── firstName (varchar)
├── lastName (varchar)
├── bio (text)
├── profileImageUrl (varchar)
├── bannerUrl (varchar)
├── walletAddress (varchar)
├── totalEarnings (bigint)
├── createdAt (timestamp)
└── updatedAt (timestamp)

videos
├── id (uuid, primary key)
├── userId (varchar, foreign key)
├── title (varchar)
├── description (text)
├── videoUrl (varchar)
├── thumbnailUrl (varchar)
├── category (varchar)
├── tags (text[])
├── viewCount (integer)
├── likeCount (integer)
├── commentCount (integer)
├── tipAmount (bigint)
├── isMonetized (boolean)
├── musicTrackId (uuid, foreign key)
└── createdAt (timestamp)

tips
├── id (uuid, primary key)
├── senderId (varchar, foreign key)
├── receiverId (varchar, foreign key)
├── videoId (uuid, foreign key)
├── amount (bigint) -- in lamports
├── message (text)
├── transactionSignature (varchar)
└── createdAt (timestamp)

music_tracks
├── id (uuid, primary key)
├── title (varchar)
├── artist (varchar)
├── genre (varchar)
├── duration (integer)
├── bpm (integer)
├── audioUrl (varchar)
├── coverUrl (varchar)
├── usageCount (integer)
├── isTrending (boolean)
├── isFeatured (boolean)
└── createdAt (timestamp)
```

## Solana Integration

### Wallet Connection
The platform supports native browser wallet integration:

```typescript
// Supported wallets
- Phantom (window.phantom?.solana)
- Solflare (window.solflare)
- Backpack (window.backpack)
```

### Sending Tips
Tips are real SOL transactions on Solana mainnet:

```typescript
// Transaction flow
1. User selects tip amount (0.1 - 10 SOL)
2. Wallet prompts for signature
3. Transaction sent to Solana mainnet
4. Confirmation waited (1 confirmation)
5. Tip recorded in database with signature
```

### Transaction Details
- Network: Solana Mainnet (api.mainnet-beta.solana.com)
- Currency: SOL (1 SOL = 1,000,000,000 lamports)
- Confirmation: Single confirmation required
- Fees: Standard Solana transaction fees (~0.000005 SOL)

## Project Structure

```
musically-solana/
├── client/
│   ├── src/
│   │   ├── components/     # React components
│   │   ├── hooks/          # Custom hooks
│   │   ├── lib/            # Utilities
│   │   └── pages/          # Page components
│   └── index.html
├── server/
│   ├── index.ts           # Server entry
│   ├── routes.ts          # API routes
│   ├── storage.ts         # Database operations
│   └── auth.ts            # Authentication
├── shared/
│   └── schema.ts          # Database schema & types
├── drizzle.config.ts      # Database config
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Development

### Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Push database schema changes
npm run db:push

# Type checking
npm run typecheck
```

### Code Style
- ESLint for linting
- Prettier for formatting
- TypeScript strict mode enabled

## Security Considerations

- All wallet transactions require user signature
- Session tokens encrypted with SESSION_SECRET
- Database queries parameterized (SQL injection protected)
- CORS configured for allowed domains
- Environment secrets never exposed to frontend

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Guidelines
- Follow existing code style
- Add tests for new features
- Update documentation as needed
- Keep commits atomic and descriptive

## Roadmap

- [ ] NFT integration for exclusive content
- [ ] Live streaming support
- [ ] Creator subscriptions
- [ ] Token-gated content
- [ ] Mobile app (React Native)
- [ ] Multi-language support
- [ ] Creator verification system

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Solana](https://solana.com) - Blockchain platform
- [Phantom](https://phantom.app) - Wallet integration
- [shadcn/ui](https://ui.shadcn.com) - UI components
- [Drizzle ORM](https://orm.drizzle.team) - Database ORM

---

Built with love on Solana
