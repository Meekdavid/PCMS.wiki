---

# Database Models Documentation

## Overview
The system uses Microsoft SQL Server with Entity Framework Core for data persistence. Below is the complete data model documentation:

## Core Models

### Account
```csharp
public class Account : BaseModel
{
    public string AccountId { get; set; }
    public string MemberId { get; set; }
    public string EmployerId { get; set; }
    public string PensionAccountNumber { get; set; }
    public AccountType AccountType { get; set; }
    public decimal TotalContributions { get; set; }
    public decimal CurrentBalance { get; set; }
    public bool IsRestricted { get; set; }
    public bool IsClosed { get; set; }
    
    // Navigation Properties
    public virtual Member Member { get; set; }
    public virtual Employer Employer { get; set; }
}
```
**Purpose**: Tracks pension accounts for members  
**Relationships**: 
- One-to-one with `Member`
- One-to-one with `Employer` (optional)

### Member
```csharp
public class Member : IdentityUser<string>, IBaseModel
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string ProfilePicture { get; set; }
    public DateTime DateOfBirth { get; set; }
    public string NationalIdentificationNumber { get; set; }
    public string BankAccountNumber { get; set; }
    public string BankName { get; set; }
    public string RefreshToken { get; set; }
    public DateTime RefreshTokenEndDate { get; set; }
    public string? EmployerId { get; set; }
    public bool IsEligibleForBenefits { get; set; }
    public MembershipType MembershipType { get; set; }
    
    // Navigation Properties
    public Employer Employer { get; set; }
    public ICollection<Account> Accounts { get; set; }
}
```
**Purpose**: Stores member information and authentication details  
**Special Features**:
- Inherits from ASP.NET Core Identity
- Supports JWT refresh tokens

### Contribution
```csharp
public class Contribution : BaseModel
{
    public string ContributionId { get; set; }
    public string MemberId { get; set; }
    public decimal Amount { get; set; }
    public string PensionAccountNumber { get; set; }
    public ContributionType ContributionType { get; set; }
    public bool IsValidated { get; set; }
    
    // Navigation Properties
    public Member Member { get; set; }
}
```
**Purpose**: Records all pension contributions  
**Business Rules**:
- Must be validated before affecting account balance
- Supports both monthly and voluntary types

## Transaction Models

### Transaction
```csharp
public class Transaction : BaseModel
{
    public string TransactionId { get; set; }
    public string DebitAccountId { get; set; }
    public string CreditAccountId { get; set; }
    public string MemberId { get; set; }
    public decimal Amount { get; set; }
    public TransactionType TransactionType { get; set; }
    public TransactionStatus TransactionStatus { get; set; }
    public bool IsReversed { get; set; }
}
```
**Purpose**: Tracks all financial transactions  
**Types**:
- Contributions
- Withdrawals
- Transfers
- Reversals

## Supporting Models

### EligibilityRule
```csharp
public class EligibilityRule : BaseModel
{
    public string RuleName { get; set; }
    public string Description { get; set; }
    public BenefitType BenefitType { get; set; }
    public decimal? ThresholdValue { get; set; }
    public bool IsBooleanRule { get; set; }
    public int EvaluationOrder { get; set; }
    public string ErrorCode { get; set; }
    public string ValidationFunction { get; set; }
}
```
**Purpose**: Configurable rules for benefit eligibility  
**Usage**:
- Minimum contribution periods
- Age requirements
- Account standing rules

### AuditLog
```csharp
public class AuditLog : BaseModel
{
    public string Action { get; set; }
    public string? MemberId { get; set; }
    public string? Details { get; set; }
}
```
**Purpose**: Tracks all system activities for compliance

---

# API Controllers Documentation

## Account Management

### `POST /api/accounts`
**Purpose**: Create new pension account  
**Request Body**:
```json
{
  "memberId": "string",
  "accountType": 1,
  "employerId": "string|null"
}
```
**Response Codes**:
- `200`: Account created
- `422`: Validation failed
- `500`: Server error

### `GET /api/accounts/{accountId}`
**Purpose**: Retrieve account details  
**Response**:
```json
{
  "accountId": "string",
  "currentBalance": 0,
  "accountType": 1
}
```

## Contribution Processing

### `POST /api/contributions`
**Purpose**: Record new contribution  
**Request Body**:
```json
{
  "memberId": "string",
  "amount": 1000,
  "contributionType": 1
}
```

### `GET /api/contributions/statements`
**Purpose**: Generate PDF statements  
**Query Params**:
- `memberId`: Required
- `startDate`: Optional
- `endDate`: Optional

## Member Services

### `POST /api/members/register`
**Purpose**: Register new member  
**Multipart Form Data**:
- Personal details
- Identification documents
- Profile image

### `GET /api/members/by-type`
**Purpose**: Filter members by type  
**Query Params**:
- `memberType`: 1 (Employer), 2 (Employee), 3 (Individual)
- `pageIndex`: Pagination index
- `pageSize`: Records per page

## Employer Services

### `PUT /api/employers/{employerId}`
**Purpose**: Update employer details  
**Multipart Form Data**:
- Company information
- Registration documents
- Logo image

### `GET /api/employers/by-status`
**Purpose**: Filter employers by active status  
**Query Params**:
- `isActive`: true/false
- Pagination parameters

## Common Response Structure
All responses follow this format:
```json
{
  "success": true,
  "responseCode": "00",
  "message": "Operation successful",
  "data": {}
}
```

## Error Handling
Standard error responses include:
- `responseCode`: Application-specific code
- `message`: Human-readable explanation
- `errors`: Array of validation errors (when applicable)

---
