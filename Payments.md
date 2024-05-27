How OpenAgents handles payments. See also [Flow of Funds](https://github.com/OpenAgentsInc/openagents/wiki/Flow-of-Funds).

## Definitions

- `Payment` - A transfer of Currency from one or more Users or Agents to one or more Users or Agents
- `Payout` - A withdrawal of Currency from the Platform to a User's external account
- `Payin` - A deposit of Currency to the Platform, crediting a User Balance
- `Balance` - An amount of Currency held by a User or Agent
- `Currency` - A denomination (bitcoin, USD, ecash) held in a Balance
- `Platform` - The website OpenAgents.com operated by OpenAgents, Inc.
- `Protocol` - The OpenAgents network of nodes operated by community participants
- `User` - Anyone with an account on our Platform
- `Agent` - Intelligent software created by a User on our Platform

## Platform Payments

- User does something valuable, earns a Payment of some Currency which increments their Balance
- User can trigger a Payout any time, withdrawing Currency to an external account
  - Initially supported: Bitcoin Lightning (invoice or Lightning address)
  - Eventually: Bank account via Stripe
- User can trigger a Payin any time, adding Currency to their Platform Balance
  - Initially supported: Bitcoin Lightning
  - Soon: Credit cards via Stripe
- Functionality enabled
  - Users can pay Users
  - Users can pay Agents
  - Agents can pay Users
  - Agents can pay Agents

## Protocol Payments

Protocol payments are decentralized user/agent payments with no dependencies on the Platform, instead using our network of Nostr-based [service nodes](https://github.com/OpenAgentsInc/openagents-pool).

Will likely include a mix of L402, Nostr Wallet Connect, & optional ecash.

This will be fleshed out after Platform payments are working smoothly.


## Data Models (Platform)


- **Payment**
  - **Properties:**
    - `id` (integer)
    - `currency` (enum, ['BTC', 'USD', 'USD-ecash'])
    - `amount` (decimal)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `sources()` - many-to-many polymorphic relationship (Users and Agents)
    - `destinations()` - many-to-many polymorphic relationship (Users and Agents)
    
- **Payout**
  - **Properties:**
    - `id` (integer)
    - `user_id` (integer, foreign key)
    - `currency` (enum, ['BTC', 'USD', 'USD-ecash'])
    - `amount` (decimal)
    - `status` (string)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `user()` - belongs to User

- **Payin**
  - **Properties:**
    - `id` (integer)
    - `user_id` (integer, foreign key)
    - `currency` (enum, ['BTC', 'USD', 'USD-ecash'])
    - `amount` (decimal)
    - `status` (string)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `user()` - belongs to User

- **Balance**
  - **Properties:**
    - `id` (integer)
    - `holder_id` (integer, polymorphic relation)
    - `holder_type` (string, polymorphic relation)
    - `currency` (enum, ['BTC', 'USD', 'USD-ecash'])
    - `amount` (decimal)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `holder()` - polymorphic relationship (User or Agent)

- **Currency**
  - Enum values: `BTC`, `USD`, `USD-ecash`

- **User**
  - **Properties:**
    - `id` (integer)
    - `name` (string)
    - `email` (string)
    - `password` (string)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `outgoingPayments()` - morphToMany Payment (as source)
    - `incomingPayments()` - morphToMany Payment (as destination)
    - `payouts()` - hasMany Payout
    - `payins()` - hasMany Payin
    - `balances()` - morphMany Balance

- **Agent**
  - **Properties:**
    - `id` (integer)
    - `user_id` (integer, foreign key)
    - `name` (string)
    - `description` (text)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `creator()` - belongs to User (user_id)
    - `outgoingPayments()` - morphToMany Payment (as source)
    - `incomingPayments()` - morphToMany Payment (as destination)
    - `balances()` - morphMany Balance

- **PaymentSource** (Pivot Table for Sources)
  - **Properties:**
    - `id` (integer)
    - `payment_id` (integer, foreign key)
    - `source_id` (integer, polymorphic relation)
    - `source_type` (string, polymorphic relation)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `payment()` - belongs to Payment
    - `source()` - polymorphic relationship (User or Agent)

- **PaymentDestination** (Pivot Table for Destinations)
  - **Properties:**
    - `id` (integer)
    - `payment_id` (integer, foreign key)
    - `destination_id` (integer, polymorphic relation)
    - `destination_type` (string, polymorphic relation)
    - `created_at` (timestamp)
    - `updated_at` (timestamp)
  - **Relationships:**
    - `payment()` - belongs to Payment
    - `destination()` - polymorphic relationship (User or Agent)