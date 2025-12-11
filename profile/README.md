# TopGun

**Offline-first in-memory data platform with CRDT sync**

Build real-time, collaborative applications that work seamlessly offline and sync automatically when back online.

## Features

- **Offline-first** — Works without internet, syncs when connected
- **CRDT-based** — Automatic conflict resolution without coordination
- **Real-time sync** — Instant updates across all connected clients
- **Lightweight** — No heavy dependencies, runs anywhere JavaScript runs

## Get Started

```bash
npm install @topgunbuild/topgun
```

```typescript
import { TopGun } from '@topgunbuild/topgun';

const gun = new TopGun();
const users = gun.get('users');

// Write data
users.get('alice').put({ name: 'Alice', status: 'online' });

// Subscribe to changes
users.get('alice').on((data) => {
  console.log('Alice updated:', data);
});
```

## Links

- [Documentation](https://topgun.build/docs)
- [Whitepaper](https://topgun.build/whitepaper)
- [GitHub](https://github.com/TopGunBuild/topgun)

## Contact

- Email: ivan@topgun.build
