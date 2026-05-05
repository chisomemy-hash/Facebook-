# Database Schema & Data Models

Complete database design for the Facebook Fintech Platform.

---

## 📋 Overview

The database uses PostgreSQL with proper normalization, constraints, and relationships. All tables include audit timestamps and soft deletes where appropriate.

---

## 👥 Users Schema

### users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone_number VARCHAR(20),
    country VARCHAR(100) NOT NULL,
    profile_picture_url TEXT,
    
    -- Authentication
    email_verified BOOLEAN DEFAULT FALSE,
    email_verified_at TIMESTAMP,
    phone_verified BOOLEAN DEFAULT FALSE,
    phone_verified_at TIMESTAMP,
    
    -- 2FA
    two_fa_enabled BOOLEAN DEFAULT FALSE,
    two_fa_secret VARCHAR(255),
    
    -- KYC
    kyc_status ENUM('not_started', 'pending_verification', 'verified', 'rejected') DEFAULT 'not_started',
    kyc_verified_at TIMESTAMP,
    kyc_document_id_type VARCHAR(50),
    kyc_document_id_number VARCHAR(100),
    kyc_document_url TEXT,
    kyc_selfie_url TEXT,
    kyc_rejection_reason TEXT,
    
    -- Account Status
    status ENUM('active', 'suspended', 'banned', 'closed') DEFAULT 'active',
    suspended_at TIMESTAMP,
    suspended_reason TEXT,
    
    -- Metadata
    last_login_at TIMESTAMP,
    login_attempts INT DEFAULT 0,
    locked_until TIMESTAMP,
    
    -- Timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_kyc_status ON users(kyc_status);
```

### user_sessions

```sql
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    token_hash VARCHAR(255) NOT NULL,
    device_info TEXT,
    ip_address INET,
    user_agent TEXT,
    
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(user_id, token_hash)
);

CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
CREATE INDEX idx_user_sessions_expires_at ON user_sessions(expires_at);
```

### user_kyc_documents

```sql
CREATE TABLE user_kyc_documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    document_type ENUM('national_id', 'passport', 'driver_license', 'voter_id'),
    document_number VARCHAR(100) NOT NULL,
    document_url TEXT NOT NULL,
    verification_status ENUM('pending', 'verified', 'rejected') DEFAULT 'pending',
    rejection_reason TEXT,
    
    verified_by UUID REFERENCES users(id),
    verified_at TIMESTAMP,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_kyc_documents_user_id ON user_kyc_documents(user_id);
```

---

## 💼 Wallets Schema

### wallets

```sql
CREATE TABLE wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    wallet_type ENUM('crypto', 'fiat') NOT NULL,
    currency VARCHAR(10) NOT NULL,
    
    -- Crypto specific
    blockchain_address VARCHAR(255),
    public_key TEXT,
    is_primary BOOLEAN DEFAULT FALSE,
    
    -- Balance
    balance NUMERIC(20, 8) NOT NULL DEFAULT 0,
    balance_locked NUMERIC(20, 8) NOT NULL DEFAULT 0,
    
    -- Status
    status ENUM('active', 'frozen', 'closed') DEFAULT 'active',
    
    -- Metadata
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    
    UNIQUE(user_id, wallet_type, currency)
);

CREATE INDEX idx_wallets_user_id ON wallets(user_id);
CREATE INDEX idx_wallets_currency ON wallets(currency);
CREATE INDEX idx_wallets_address ON wallets(blockchain_address);
```

### wallet_transactions

```sql
CREATE TABLE wallet_transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id UUID NOT NULL REFERENCES wallets(id),
    type ENUM('credit', 'debit') NOT NULL,
    amount NUMERIC(20, 8) NOT NULL,
    balance_after NUMERIC(20, 8) NOT NULL,
    
    description TEXT,
    reference_id UUID,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_wallet_transactions_wallet_id ON wallet_transactions(wallet_id);
CREATE INDEX idx_wallet_transactions_created_at ON wallet_transactions(created_at);
```

---

## 💱 Transactions Schema

### transactions

```sql
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Participants
    initiator_id UUID NOT NULL REFERENCES users(id),
    from_wallet_id UUID NOT NULL REFERENCES wallets(id),
    to_wallet_id UUID REFERENCES wallets(id),
    to_address VARCHAR(255),
    
    -- Transaction Details
    transaction_type ENUM('crypto_send', 'fiat_send', 'fiat_deposit', 'fiat_withdrawal', 'crypto_buy', 'crypto_sell') NOT NULL,
    amount NUMERIC(20, 8) NOT NULL,
    fee NUMERIC(20, 8) NOT NULL,
    
    -- Blockchain
    blockchain_tx_hash VARCHAR(255),
    blockchain_network VARCHAR(50),
    confirmation_count INT DEFAULT 0,
    
    -- Status
    status ENUM('pending', 'processing', 'completed', 'failed', 'cancelled') DEFAULT 'pending',
    error_message TEXT,
    
    -- Metadata
    description TEXT,
    metadata JSONB,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);

CREATE INDEX idx_transactions_initiator_id ON transactions(initiator_id);
CREATE INDEX idx_transactions_from_wallet_id ON transactions(from_wallet_id);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_created_at ON transactions(created_at);
CREATE INDEX idx_transactions_blockchain_tx_hash ON transactions(blockchain_tx_hash);
```

### transaction_logs

```sql
CREATE TABLE transaction_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id UUID NOT NULL REFERENCES transactions(id),
    
    status_from ENUM('pending', 'processing', 'completed', 'failed', 'cancelled'),
    status_to ENUM('pending', 'processing', 'completed', 'failed', 'cancelled'),
    
    reason TEXT,
    timestamp TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_transaction_logs_transaction_id ON transaction_logs(transaction_id);
```

---

## 🎁 Gift Cards Schema

### giftcards

```sql
CREATE TABLE giftcards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    seller_id UUID NOT NULL REFERENCES users(id),
    
    -- Card Details
    title VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL,
    description TEXT,
    
    -- Value
    original_value NUMERIC(12, 2) NOT NULL,
    selling_price NUMERIC(12, 2) NOT NULL,
    currency VARCHAR(10) NOT NULL,
    discount_percentage NUMERIC(5, 2),
    
    -- Verification
    verification_status ENUM('pending', 'verified', 'rejected', 'expired') DEFAULT 'pending',
    verified_by UUID REFERENCES users(id),
    verified_at TIMESTAMP,
    verification_reason TEXT,
    
    -- Card Code (encrypted)
    card_code_encrypted TEXT NOT NULL,
    
    -- Status
    status ENUM('available', 'sold', 'delisted', 'expired') DEFAULT 'available',
    
    -- Media
    image_url TEXT,
    
    -- Ratings
    rating_count INT DEFAULT 0,
    rating_average NUMERIC(3, 2) DEFAULT 0,
    
    -- Timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_giftcards_seller_id ON giftcards(seller_id);
CREATE INDEX idx_giftcards_category ON giftcards(category);
CREATE INDEX idx_giftcards_status ON giftcards(status);
CREATE INDEX idx_giftcards_verification_status ON giftcards(verification_status);
```

### giftcard_orders

```sql
CREATE TABLE giftcard_orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    buyer_id UUID NOT NULL REFERENCES users(id),
    giftcard_id UUID NOT NULL REFERENCES giftcards(id),
    seller_id UUID NOT NULL REFERENCES users(id),
    
    -- Payment
    price NUMERIC(12, 2) NOT NULL,
    currency VARCHAR(10) NOT NULL,
    fee NUMERIC(12, 2) NOT NULL DEFAULT 0,
    total_amount NUMERIC(12, 2) NOT NULL,
    payment_wallet_id UUID REFERENCES wallets(id),
    
    -- Status
    status ENUM('pending_payment', 'processing', 'completed', 'failed', 'disputed', 'refunded') DEFAULT 'pending_payment',
    
    -- Delivery
    card_code_delivered_at TIMESTAMP,
    delivery_method ENUM('auto', 'manual') DEFAULT 'auto',
    
    -- Timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);

CREATE INDEX idx_giftcard_orders_buyer_id ON giftcard_orders(buyer_id);
CREATE INDEX idx_giftcard_orders_giftcard_id ON giftcard_orders(giftcard_id);
CREATE INDEX idx_giftcard_orders_status ON giftcard_orders(status);
```

### giftcard_reviews

```sql
CREATE TABLE giftcard_reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    giftcard_id UUID NOT NULL REFERENCES giftcards(id),
    order_id UUID NOT NULL REFERENCES giftcard_orders(id),
    reviewer_id UUID NOT NULL REFERENCES users(id),
    
    rating INT NOT NULL CHECK (rating >= 1 AND rating <= 5),
    review_text TEXT,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_giftcard_reviews_giftcard_id ON giftcard_reviews(giftcard_id);
```

---

## 💹 Trading Schema

### exchange_rates

```sql
CREATE TABLE exchange_rates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_currency VARCHAR(10) NOT NULL,
    to_currency VARCHAR(10) NOT NULL,
    rate NUMERIC(18, 8) NOT NULL,
    source VARCHAR(100),
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(from_currency, to_currency)
);

CREATE INDEX idx_exchange_rates_currencies ON exchange_rates(from_currency, to_currency);
```

### trades

```sql
CREATE TABLE trades (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    
    -- Trade Details
    trade_type ENUM('buy', 'sell') NOT NULL,
    crypto_currency VARCHAR(10) NOT NULL,
    crypto_amount NUMERIC(20, 8) NOT NULL,
    
    fiat_currency VARCHAR(10) NOT NULL,
    fiat_amount NUMERIC(18, 2) NOT NULL,
    
    -- Wallets
    crypto_wallet_id UUID NOT NULL REFERENCES wallets(id),
    fiat_wallet_id UUID NOT NULL REFERENCES wallets(id),
    
    -- Rate
    exchange_rate NUMERIC(18, 8) NOT NULL,
    
    -- Status
    status ENUM('pending', 'completed', 'failed', 'cancelled') DEFAULT 'pending',
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);

CREATE INDEX idx_trades_user_id ON trades(user_id);
CREATE INDEX idx_trades_status ON trades(status);
```

---

## 🚨 Disputes Schema

### disputes

```sql
CREATE TABLE disputes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complainant_id UUID NOT NULL REFERENCES users(id),
    respondent_id UUID REFERENCES users(id),
    
    -- Dispute Details
    dispute_type ENUM('giftcard', 'transaction', 'payment', 'other') NOT NULL,
    related_order_id UUID,
    related_transaction_id UUID,
    
    subject VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    
    -- Evidence
    evidence JSONB,
    
    -- Status
    status ENUM('open', 'in_review', 'resolved', 'closed') DEFAULT 'open',
    resolution VARCHAR(255),
    
    -- Admin
    assigned_to UUID REFERENCES users(id),
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    resolved_at TIMESTAMP
);

CREATE INDEX idx_disputes_complainant_id ON disputes(complainant_id);
CREATE INDEX idx_disputes_status ON disputes(status);
```

---

## 🔔 Notifications Schema

### notifications

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    
    type ENUM('transaction', 'security', 'promotion', 'system') NOT NULL,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    
    related_entity_type VARCHAR(50),
    related_entity_id UUID,
    
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_is_read ON notifications(is_read);
```

---

## 📊 Admin Schema

### admin_logs

```sql
CREATE TABLE admin_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    admin_id UUID NOT NULL REFERENCES users(id),
    
    action_type ENUM('user_ban', 'user_verify', 'transaction_review', 'dispute_resolve', 'rate_update', 'system_config') NOT NULL,
    target_type VARCHAR(50),
    target_id UUID,
    
    changes JSONB,
    reason TEXT,
    
    ip_address INET,
    user_agent TEXT,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_admin_logs_admin_id ON admin_logs(admin_id);
CREATE INDEX idx_admin_logs_action_type ON admin_logs(action_type);
```

### compliance_checks

```sql
CREATE TABLE compliance_checks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    
    check_type ENUM('aml', 'kyc', 'sanctions', 'pep') NOT NULL,
    status ENUM('passed', 'failed', 'pending_review') DEFAULT 'pending_review',
    
    details JSONB,
    result_reason TEXT,
    
    checked_by UUID REFERENCES users(id),
    checked_at TIMESTAMP,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_compliance_checks_user_id ON compliance_checks(user_id);
```

---

## 📈 Analytics Schema

### daily_stats

```sql
CREATE TABLE daily_stats (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    date DATE NOT NULL UNIQUE,
    
    total_users INT DEFAULT 0,
    new_users INT DEFAULT 0,
    active_users INT DEFAULT 0,
    
    total_transactions INT DEFAULT 0,
    successful_transactions INT DEFAULT 0,
    transaction_volume NUMERIC(20, 2) DEFAULT 0,
    
    total_giftcards_sold INT DEFAULT 0,
    giftcards_volume NUMERIC(18, 2) DEFAULT 0,
    
    total_disputes INT DEFAULT 0,
    resolved_disputes INT DEFAULT 0,
    
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_daily_stats_date ON daily_stats(date);
```

---

## 🔑 Constraints & Relationships

### Key Constraints

- **Primary Keys**: UUIDs for all entities
- **Foreign Keys**: Enforce referential integrity with CASCADE/RESTRICT
- **Unique Constraints**: Email, wallet combinations, session tokens
- **Check Constraints**: Valid ranges for numeric fields (amounts, ratings)

### Indexes

- **Performance**: Indexes on frequently queried columns (user_id, status, created_at)
- **Search**: Full-text indexes for titles and descriptions (future)
- **Composite**: Multi-column indexes for common filter combinations

---

## 🔄 Audit Trail

Every modifying table includes:
- `created_at` - Record creation timestamp
- `updated_at` - Last modification timestamp
- `deleted_at` - Soft delete timestamp (for retention)

Transaction logs maintain a complete audit trail for compliance.

---

## 📊 Example Queries

### User with Wallets and Recent Transactions

```sql
SELECT 
    u.id, u.email, u.kyc_status,
    w.id as wallet_id, w.currency, w.balance,
    t.id as transaction_id, t.status, t.amount
FROM users u
LEFT JOIN wallets w ON u.id = w.user_id
LEFT JOIN transactions t ON w.id = t.from_wallet_id
WHERE u.id = $1
ORDER BY t.created_at DESC;
```

### Gift Card Sales Statistics

```sql
SELECT 
    DATE(go.created_at) as date,
    COUNT(go.id) as total_orders,
    SUM(go.total_amount) as total_revenue,
    AVG(gr.rating) as avg_rating
FROM giftcard_orders go
LEFT JOIN giftcard_reviews gr ON go.id = gr.order_id
WHERE go.created_at >= NOW() - INTERVAL '30 days'
GROUP BY DATE(go.created_at)
ORDER BY date DESC;
```

---

**Last Updated**: 2026-05-05
