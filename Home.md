---

# 📚 Complete Database Models Documentation

## Core Entities

### 1. `Account`
```csharp
public class Account : BaseModel {
    public string AccountId { get; set; }
    public string MemberId { get; set; }
    public string EmployerId { get; set; } = "N/A";
    public AccountType AccountType { get; set; } // 1=Individual, 2=Employer-sponsored
    public decimal CurrentBalance { get; set; }
    public bool IsRestricted { get; set; }
    // Navigation
    public Member Member { get; set; }
    public Employer Employer { get; set; }
}
```
**Relationships**:  
- 1 Member → Many Accounts  
- 1 Employer → Many Accounts  

---

### 2. `Member`
```csharp
public class Member : IdentityUser<string> {
    public string NationalIdentificationNumber { get; set; }
    public DateTime DateOfBirth { get; set; }
    public bool IsEligibleForBenefits { get; set; }
    public string? EmployerId { get; set; }
    // Navigation
    public Employer Employer { get; set; }
    public ICollection<Account> Accounts { get; set; }
}
```
**Special Features**:  
- JWT authentication via ASP.NET Identity  
- Refresh token support  

---

### 3. `Employer`
```csharp
public class Employer : BaseModel {
    public string RegistrationNumber { get; set; }
    public decimal PensionContributionRate { get; set; } // e.g., 7.5%
    public bool IsActive { get; set; }
    // Navigation
    public ICollection<Member> Employees { get; set; }
}
```

---

### 4. `Contribution`
```csharp
public class Contribution : BaseModel {
    public string MemberId { get; set; }
    public decimal Amount { get; set; }
    public ContributionType ContributionType { get; set; } // Monthly/Voluntary
    public bool IsValidated { get; set; }
    // Navigation
    public Member Member { get; set; }
    public Transaction Transaction { get; set; }
}
```

---

### 5. `Transaction`
```csharp
public class Transaction : BaseModel {
    public string DebitAccountId { get; set; }
    public string CreditAccountId { get; set; }
    public decimal Amount { get; set; }
    public TransactionStatus Status { get; set; } // Pending/Completed/Failed
    public bool IsReversed { get; set; }
}
```

---

## Supporting Models

### 6. `BenefitEligibility`
```csharp
public class BenefitEligibility : BaseModel {
    public string MemberId { get; set; }
    public bool IsEligible { get; set; }
    public string EligibilityReason { get; set; }
    // Navigation
    public Member Member { get; set; }
    public EligibilityRule Rule { get; set; }
}
```

### 7. `EligibilityRule`
```csharp
public class EligibilityRule : BaseModel {
    public BenefitType BenefitType { get; set; }
    public decimal? ThresholdValue { get; set; } // e.g., Minimum 60 months
    public string ValidationFunction { get; set; } // Custom rule logic
}
```

### 8. `AuditLog` & `ErrorLog`
```csharp
public class AuditLog : BaseModel {
    public string Action { get; set; } // "Created Account"
    public string MemberId { get; set; }
}

public class ErrorLog : BaseModel {
    public string StackTrace { get; set; }
    public bool IsResolved { get; set; }
}
```

### 9. `Notification`
```csharp
public class Notification : BaseModel {
    public string MemberId { get; set; }
    public NotificationType Type { get; set; } // Email/SMS
    public bool IsSuccess { get; set; }
}
```

---

# 🚀 Complete API Endpoints Documentation

## Account Controller

| Endpoint | Method | Description | Parameters |
|----------|--------|-------------|------------|
| `/api/accounts` | POST | Create new account | `NewAccountRequest` |
| `/api/accounts/{id}` | GET | Get account by ID | `accountId` |
| `/api/accounts/member/{memberId}` | GET | Get all accounts for member | `memberId` |

**Sample Request**:
```http
POST /api/accounts
Content-Type: application/json

{
  "memberId": "mem_123",
  "accountType": 1
}
```

---

## Contribution Controller

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/contributions` | POST | Record new contribution |
| `/api/contributions/withdraw` | POST | Process withdrawal |
| `/api/contributions/eligibility/{memberId}` | GET | Check benefit eligibility |

**Withdrawal Rules**:
1. Member must have `IsEligibleForBenefits=true`
2. Minimum withdrawal = ₦10,000
3. Account balance must cover withdrawal + fees

---

## Member Controller

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/members/register` | POST | Register new member |
| `/api/members/by-type` | GET | Filter by type (1=Employer, 2=Employee, 3=Individual) |
| `/api/members/{id}` | DELETE | Soft delete member |

**Registration Flow**:
```mermaid
sequenceDiagram
    User->>API: Submit registration form
    API->>Database: Validate uniqueness
    API->>Storage: Upload documents
    API->>EmailService: Send verification
```

---

## Employer Controller

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/employers` | POST | Register employer |
| `/api/employers/by-status` | GET | Filter by active/inactive |
| `/api/employers/{id}/employees` | GET | Get all employees |

**Data Validation**:
- Company name: Min 2 chars
- Registration number: Valid CAC format
- Pension rate: Between 5-15%

---

# 🔐 Security Headers
All APIs require:
```http
Authorization: Bearer <JWT>
X-Request-ID: <CorrelationID>
```

# 📊 Database Schema Diagram
```mermaid
erDiagram
    MEMBER ||--o{ ACCOUNT : has
    EMPLOYER ||--o{ MEMBER : employs
    CONTRIBUTION }|--|| MEMBER : for
    TRANSACTION }|--|| ACCOUNT : debits
    BENEFIT_ELIGIBILITY }|--|| ELIGIBILITY_RULE : uses
```
