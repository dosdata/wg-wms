# Frozen Bakery WMS - Technical Documentation
## เอกสารเทคนิค

---

## 📑 สารบัญ

1. [ภาพรวมเทคนิค](#ภาพรวมเทคนิค)
2. [Stack เทคโนโลยี](#stack-เทคโนโลยี)
3. [สถาปัตยกรรมระบบ](#สถาปัตยกรรมระบบ)
4. [Database Schema](#database-schema)
5. [API Endpoints](#api-endpoints)
6. [Authentication & Authorization](#authentication--authorization)
7. [Deployment Architecture](#deployment-architecture)

---

## ภาพรวมเทคนิค

**Frozen Bakery WMS** ถูกสร้างด้วยสถาปัตยกรรมแบบ Modern Web Application ที่มีการแยกส่วน Frontend และ Backend อย่างชัดเจน ระบบใช้ tRPC เป็นตัวเชื่อมต่อ API ที่มีความปลอดภัยและมีการตรวจสอบประเภทข้อมูล (Type-safe)

**หลักการออกแบบ**:

- **Type Safety**: ใช้ TypeScript ตลอดทั้งระบบ เพื่อให้มั่นใจว่าข้อมูลมีประเภทที่ถูกต้อง
- **Separation of Concerns**: แยกส่วน Frontend (UI), Backend (Logic), และ Database (Data) อย่างชัดเจน
- **Security First**: ใช้ OAuth สำหรับการตรวจสอบตัวตน และ Role-based Access Control สำหรับการควบคุมการเข้าถึง
- **Performance**: ใช้ React Query สำหรับการจัดการ State และ Caching ของข้อมูล
- **Testing**: ใช้ Vitest สำหรับการทดสอบ Unit Tests

---

## Stack เทคโนโลยี

### Frontend

| เทคโนโลยี | เวอร์ชัน | วัตถุประสงค์ |
|----------|--------|----------|
| **React** | 19.2.1 | UI Framework |
| **TypeScript** | 5.9.3 | Type-safe Language |
| **Tailwind CSS** | 4.1.14 | Styling & Layout |
| **shadcn/ui** | Latest | Pre-built UI Components |
| **React Query** | 5.90.2 | State Management & Caching |
| **tRPC Client** | 11.6.0 | Type-safe API Client |
| **Vite** | 7.1.7 | Build Tool & Dev Server |
| **Wouter** | 3.3.5 | Routing |
| **Recharts** | 2.15.2 | Data Visualization |
| **QRCode** | 1.5.4 | QR Code Generation |
| **XLSX** | 0.18.5 | Excel Export |

### Backend

| เทคโนโลยี | เวอร์ชัน | วัตถุประสงค์ |
|----------|--------|----------|
| **Node.js** | 22.13.0 | Runtime |
| **Express.js** | 4.21.2 | Web Framework |
| **tRPC Server** | 11.6.0 | Type-safe API Framework |
| **TypeScript** | 5.9.3 | Type-safe Language |
| **Drizzle ORM** | 0.44.5 | Database ORM |
| **PostgreSQL** | Latest | Database |
| **AWS SDK** | 3.693.0 | S3 Storage |
| **Vitest** | 2.1.4 | Testing Framework |

### DevOps & Deployment

| เทคโนโลยี | วัตถุประสงค์ |
|----------|----------|
| **Manus Platform** | Hosting & Deployment |
| **Docker** | Containerization (ถ้าต้องการ) |
| **GitHub** | Version Control |

---

## สถาปัตยกรรมระบบ

### Diagram ระบบ

```
┌─────────────────────────────────────────────────────────────┐
│                        Client (Browser)                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  React 19 + TypeScript + Tailwind CSS + shadcn/ui   │   │
│  │  - Dashboard, Items Master, Inventory Lots, etc.    │   │
│  │  - QR Scanner, Reports, User Management             │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────────┬─────────────────────────────────────┘
                         │ HTTP/HTTPS
                         │ tRPC API Calls
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Manus Platform                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Express.js + tRPC Server + TypeScript               │   │
│  │  - Authentication (OAuth)                            │   │
│  │  - Authorization (Role-based Access Control)         │   │
│  │  - Business Logic (FEFO, Auto-Pick, etc.)            │   │
│  │  - API Endpoints (tRPC Procedures)                   │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Drizzle ORM + PostgreSQL                            │   │
│  │  - Items, Inventory Lots, Stock Transactions         │   │
│  │  - Storage Locations, Temperature Logs, Users        │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  AWS S3 Storage                                      │   │
│  │  - QR Code Images, Reports, Attachments              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

**ตัวอย่าง: บันทึกการรับเข้า (Receive IN)**

```
1. User fills form in React Component
   ↓
2. Form validation in TypeScript
   ↓
3. Send tRPC mutation to Backend
   ↓
4. Backend validates input (Zod schema)
   ↓
5. Check user role (Authorization)
   ↓
6. Insert data into PostgreSQL via Drizzle ORM
   ↓
7. Calculate expiry date
   ↓
8. Generate QR Code and upload to S3
   ↓
9. Return response to Frontend
   ↓
10. Update React Query cache
    ↓
11. Show success message to user
```

---

## Database Schema

### ER Diagram

```
Items
├── id (PK)
├── code (Unique)
├── name
├── category (RM/WIP/FG)
└── shelfLife (days)

InventoryLots
├── id (PK)
├── itemId (FK → Items)
├── quantity
├── receivedDate
├── expiryDate
├── location (FK → StorageLocations)
├── supplier
└── status (active/expired)

StockTransactions
├── id (PK)
├── type (IN/OUT/ADJUST/TRANSFER)
├── itemId (FK → Items)
├── lotId (FK → InventoryLots)
├── quantity
├── fromLocation (FK → StorageLocations)
├── toLocation (FK → StorageLocations)
├── userId (FK → Users)
├── timestamp
└── notes

StorageLocations
├── id (PK)
├── zone
├── shelf
├── capacity
└── currentUsage

TemperatureLogs
├── id (PK)
├── locationId (FK → StorageLocations)
├── temperature
├── timestamp
└── status (normal/warning/critical)

Users
├── id (PK)
├── email (Unique)
├── name
├── role (admin/supervisor/operator/user)
└── createdAt
```

### Tables Detail

#### Items Table

```sql
CREATE TABLE items (
  id UUID PRIMARY KEY,
  code VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  category VARCHAR(10) NOT NULL, -- RM, WIP, FG
  shelfLife INT NOT NULL DEFAULT 90, -- days
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
);
```

#### InventoryLots Table

```sql
CREATE TABLE inventoryLots (
  id UUID PRIMARY KEY,
  itemId UUID NOT NULL REFERENCES items(id),
  quantity DECIMAL(10, 2) NOT NULL,
  receivedDate DATE NOT NULL,
  expiryDate DATE NOT NULL,
  locationId UUID NOT NULL REFERENCES storageLocations(id),
  supplier VARCHAR(255),
  status VARCHAR(20) DEFAULT 'active', -- active, expired
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
);
```

#### StockTransactions Table

```sql
CREATE TABLE stockTransactions (
  id UUID PRIMARY KEY,
  type VARCHAR(20) NOT NULL, -- IN, OUT, ADJUST, TRANSFER
  itemId UUID NOT NULL REFERENCES items(id),
  lotId UUID REFERENCES inventoryLots(id),
  quantity DECIMAL(10, 2) NOT NULL,
  fromLocationId UUID REFERENCES storageLocations(id),
  toLocationId UUID REFERENCES storageLocations(id),
  userId UUID NOT NULL REFERENCES users(id),
  timestamp TIMESTAMP DEFAULT NOW(),
  notes TEXT,
  createdAt TIMESTAMP DEFAULT NOW()
);
```

#### StorageLocations Table

```sql
CREATE TABLE storageLocations (
  id UUID PRIMARY KEY,
  zone VARCHAR(50) NOT NULL,
  shelf VARCHAR(50) NOT NULL,
  capacity DECIMAL(10, 2) NOT NULL,
  currentUsage DECIMAL(10, 2) DEFAULT 0,
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
);
```

#### TemperatureLogs Table

```sql
CREATE TABLE temperatureLogs (
  id UUID PRIMARY KEY,
  locationId UUID NOT NULL REFERENCES storageLocations(id),
  temperature DECIMAL(5, 2) NOT NULL,
  timestamp TIMESTAMP DEFAULT NOW(),
  status VARCHAR(20) DEFAULT 'normal', -- normal, warning, critical
  createdAt TIMESTAMP DEFAULT NOW()
);
```

#### Users Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  role VARCHAR(20) NOT NULL DEFAULT 'user', -- admin, supervisor, operator, user
  createdAt TIMESTAMP DEFAULT NOW(),
  updatedAt TIMESTAMP DEFAULT NOW()
);
```

---

## API Endpoints

### tRPC Procedures

ระบบใช้ tRPC ซึ่งเป็น RPC Framework ที่มีการตรวจสอบประเภทข้อมูล ไม่มี REST endpoints แบบดั้งเดิม แต่ใช้ tRPC procedures แทน

#### Items Procedures

```typescript
// Get all items
trpc.items.getAll.useQuery()

// Get item by ID
trpc.items.getById.useQuery({ id: "..." })

// Create item
trpc.items.create.useMutation({
  code: "SKU-001",
  name: "Item Name",
  category: "RM",
  shelfLife: 90
})

// Update item
trpc.items.update.useMutation({
  id: "...",
  name: "New Name",
  shelfLife: 120
})

// Delete item
trpc.items.delete.useMutation({ id: "..." })
```

#### Inventory Lots Procedures

```typescript
// Get all lots
trpc.lots.getAll.useQuery()

// Get lot by ID
trpc.lots.getById.useQuery({ id: "..." })

// Receive IN (create new lot)
trpc.lots.receiveIn.useMutation({
  itemId: "...",
  quantity: 100,
  receivedDate: "2026-03-07",
  expiryDate: "2026-06-05",
  locationId: "...",
  supplier: "Supplier Name"
})

// Issue OUT (reduce lot quantity)
trpc.lots.issueOut.useMutation({
  lotId: "...",
  quantity: 50
})

// Get FEFO suggestion
trpc.lots.getAutoPickSuggestion.useQuery({ itemId: "..." })
```

#### Stock Transactions Procedures

```typescript
// Get all transactions
trpc.transactions.getAll.useQuery()

// Create transaction
trpc.transactions.create.useMutation({
  type: "IN|OUT|ADJUST|TRANSFER",
  itemId: "...",
  lotId: "...",
  quantity: 50,
  fromLocationId: "...",
  toLocationId: "...",
  notes: "..."
})
```

#### Storage Locations Procedures

```typescript
// Get all locations
trpc.locations.getAll.useQuery()

// Create location
trpc.locations.create.useMutation({
  zone: "Zone A",
  shelf: "Shelf 1",
  capacity: 100
})

// Update location
trpc.locations.update.useMutation({
  id: "...",
  capacity: 150
})
```

#### Temperature Logs Procedures

```typescript
// Get all temperature logs
trpc.temperatureLogs.getAll.useQuery()

// Record temperature
trpc.temperatureLogs.record.useMutation({
  locationId: "...",
  temperature: -18.5
})

// Get temperature logs by location and date range
trpc.temperatureLogs.getByLocationAndDateRange.useQuery({
  locationId: "...",
  startDate: "2026-03-01",
  endDate: "2026-03-07"
})
```

#### Reports Procedures

```typescript
// Get stock summary report
trpc.reports.getStockSummary.useQuery()

// Get temperature logs report
trpc.reports.getTemperatureLogsReport.useQuery({
  locationId: "...",
  startDate: "2026-03-01",
  endDate: "2026-03-07"
})

// Get stock transactions report
trpc.reports.getStockTransactionsReport.useQuery({
  type: "IN|OUT|ADJUST|TRANSFER",
  startDate: "2026-03-01",
  endDate: "2026-03-07"
})
```

#### User Management Procedures

```typescript
// Get all users (Admin only)
trpc.users.getAll.useQuery()

// Update user role (Admin only)
trpc.users.updateRole.useMutation({
  userId: "...",
  role: "admin|supervisor|operator|user"
})

// Get current user
trpc.auth.me.useQuery()

// Logout
trpc.auth.logout.useMutation()
```

---

## Authentication & Authorization

### OAuth Flow

ระบบใช้ Manus OAuth สำหรับการตรวจสอบตัวตน

```
1. User clicks "Login" button
   ↓
2. Redirect to Manus OAuth Portal
   ↓
3. User enters credentials
   ↓
4. Manus OAuth redirects back with auth code
   ↓
5. Backend exchanges code for access token
   ↓
6. Backend creates session cookie
   ↓
7. User is logged in
```

### Role-Based Access Control (RBAC)

| Role | Dashboard | Items | Lots | Transactions | Reports | Users | Temp Logs |
|------|-----------|-------|------|--------------|---------|-------|-----------|
| **Admin** | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full | ✅ Full |
| **Supervisor** | ✅ View | ✅ View | ✅ View | ✅ View | ✅ Full | ❌ | ✅ View |
| **Operator** | ✅ View | ✅ View | ✅ Full | ✅ Full | ❌ | ❌ | ✅ Record |
| **User** | ✅ View | ✅ View | ✅ View | ✅ View | ❌ | ❌ | ❌ |

### Protected Procedures

```typescript
// Example: Only Admin can access
adminOnlyProcedure: protectedProcedure
  .use(({ ctx, next }) => {
    if (ctx.user.role !== 'admin') {
      throw new TRPCError({ code: 'FORBIDDEN' });
    }
    return next({ ctx });
  })

// Example: Admin or Supervisor
supervisorOrAdminProcedure: protectedProcedure
  .use(({ ctx, next }) => {
    if (!['admin', 'supervisor'].includes(ctx.user.role)) {
      throw new TRPCError({ code: 'FORBIDDEN' });
    }
    return next({ ctx });
  })
```

---

## Deployment Architecture

### Manus Platform Deployment

ระบบถูก Deploy บน Manus Platform ซึ่งจัดการ:

- **Frontend Hosting**: Vite build ถูก serve บน CDN
- **Backend Hosting**: Express.js server ถูก run บน Node.js runtime
- **Database**: PostgreSQL managed database
- **Storage**: AWS S3 integration สำหรับ QR Code และไฟล์อื่นๆ
- **SSL/TLS**: Automatic HTTPS
- **Auto-scaling**: Automatic scaling based on traffic

### Build & Deploy Process

```
1. Push code to GitHub
   ↓
2. Manus Platform detects changes
   ↓
3. Run tests (Vitest)
   ↓
4. Build Frontend (Vite)
   ↓
5. Build Backend (esbuild)
   ↓
6. Deploy to Manus Platform
   ↓
7. Update database migrations (if needed)
   ↓
8. Restart services
   ↓
9. Run smoke tests
   ↓
10. System is live
```

### Environment Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `DATABASE_URL` | PostgreSQL connection | `postgresql://user:pass@host/db` |
| `JWT_SECRET` | Session signing secret | `(auto-generated)` |
| `VITE_APP_ID` | OAuth app ID | `(provided by Manus)` |
| `OAUTH_SERVER_URL` | OAuth server URL | `https://api.manus.im` |
| `VITE_OAUTH_PORTAL_URL` | OAuth portal URL | `https://auth.manus.im` |
| `BUILT_IN_FORGE_API_URL` | Manus API URL | `https://api.manus.im` |
| `BUILT_IN_FORGE_API_KEY` | Manus API key | `(auto-generated)` |

---

## Development Workflow

### Setup Development Environment

```bash
# Clone repository
git clone <repo-url>
cd frozen-bakery-wms

# Install dependencies
pnpm install

# Setup environment variables
cp .env.example .env.local

# Run database migrations
pnpm db:push

# Start development server
pnpm dev
```

### Development Commands

```bash
# Start dev server
pnpm dev

# Run tests
pnpm test

# Build for production
pnpm build

# Start production server
pnpm start

# Format code
pnpm format

# Type check
pnpm check

# Database migrations
pnpm db:push
```

### Testing

ระบบใช้ Vitest สำหรับ Unit Testing

```bash
# Run all tests
pnpm test

# Run tests in watch mode
pnpm test --watch

# Run specific test file
pnpm test server/items.test.ts

# Generate coverage report
pnpm test --coverage
```

---

## Performance Considerations

### Frontend Optimization

- **Code Splitting**: Vite automatically splits code by route
- **Lazy Loading**: Components are lazy-loaded when needed
- **Caching**: React Query caches API responses
- **Image Optimization**: Images are optimized for web

### Backend Optimization

- **Database Indexing**: Indexes on frequently queried columns
- **Query Optimization**: Drizzle ORM generates optimized SQL
- **Caching**: Responses are cached where appropriate
- **Pagination**: Large datasets are paginated

### Database Optimization

- **Indexes**: Created on `itemId`, `locationId`, `userId` columns
- **Partitioning**: Temperature logs can be partitioned by date
- **Archiving**: Old transactions can be archived

---

## Security Considerations

### Data Protection

- **Encryption in Transit**: All data is encrypted with HTTPS/TLS
- **Encryption at Rest**: Database and storage are encrypted
- **SQL Injection Prevention**: Using Drizzle ORM prevents SQL injection
- **XSS Prevention**: React automatically escapes user input

### Access Control

- **Role-Based Access Control**: Users can only access data they're authorized to
- **Session Management**: Sessions are managed securely with JWT
- **Audit Trail**: All changes are logged for audit purposes

### API Security

- **Type Safety**: tRPC ensures type-safe API calls
- **Input Validation**: All inputs are validated with Zod schemas
- **Rate Limiting**: API endpoints have rate limiting (if configured)

---

## Monitoring & Logging

### Available Logs

- **Dev Server Logs**: Server startup, HMR updates, warnings
- **Browser Console Logs**: Client-side errors and debug messages
- **Network Logs**: HTTP requests with status and duration
- **Session Replay**: User interaction events

### Log Location

```
.manus-logs/
├── devserver.log          # Server logs
├── browserConsole.log     # Client logs
├── networkRequests.log    # Network logs
└── sessionReplay.log      # User interactions
```

---

**เอกสารนี้จัดทำโดย**: Manus AI  
**วันที่**: มีนาคม 2026  
**เวอร์ชัน**: 1.0
