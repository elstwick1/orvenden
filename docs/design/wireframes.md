# Privilege First — Low-Fidelity Wireframes
**Direction:** Quiet Hospitality Intelligence. Mobile-first, premium but welcoming.

## 1. Home
```text
┌─────────────────────────────────────────────────────────────┐
│ ORVENDEN / PRIVILEGE FIRST        How it works  Sign in     │
├─────────────────────────────────────────────────────────────┤
│ YOUR PRIVILEGES. BETTER POSSIBILITIES.                      │
│ Discover what you have. Understand what you can use.        │
│ Make more possible.                                         │
│ [Explore how it works] [Plan a trip]                         │
├─────────────────────────────────────────────────────────────┤
│ FROM PRIVILEGE TO EXPERIENCE                                │
│ Discover → Verify → Match → Activate                         │
├─────────────────────────────────────────────────────────────┤
│ START WITH TRAVEL & HOSPITALITY                              │
│ Hotel / Airline / Lounge / Card / Loyalty / Partner offers  │
├─────────────────────────────────────────────────────────────┤
│ FAMILY FIRST, WITH PERMISSION                                │
│ Coordinate benefits without assuming they are transferable. │
├─────────────────────────────────────────────────────────────┤
│ [Review my travel privileges]                               │
└─────────────────────────────────────────────────────────────┘
```

## 2. Member overview
```text
┌─────────────────────────────────────────────────────────────┐
│ Good afternoon, [Name]                                      │
│ Your privilege overview                                     │
├─────────────────────────────────────────────────────────────┤
│ 04 Records   02 Verified   01 Expiring soon                 │
├─────────────────────────────────────────────────────────────┤
│ MY PRIVILEGES                                                │
│ [Hotel membership] SOURCE VERIFIED · expires [date]        │
│ [Card travel benefit] NEEDS VERIFICATION                     │
│ [Airline points] USER REPORTED · check eligibility           │
├─────────────────────────────────────────────────────────────┤
│ [Add a privilege] [Plan a trip]                              │
└─────────────────────────────────────────────────────────────┘
```

## 3. Add privilege
```text
┌─────────────────────────────────────────────────────────────┐
│ Add a benefit                                                │
│ Benefit name / issuer                                        │
│ Who owns it? [Me / Invited owner]                            │
│ Category [Hotel / Airline / Card / Membership / Other]      │
│ Source or terms URL                                          │
│ Expiry / region                                              │
│ Who may use it? [Unknown until checked]                      │
│ [ ] I have permission to submit this information             │
│ Note: Never enter passwords, PINs, CVVs or full card numbers.│
│ [Save as unverified]                                         │
└─────────────────────────────────────────────────────────────┘
```

## 4. Verification detail
```text
┌─────────────────────────────────────────────────────────────┐
│ [Benefit name]                                               │
│ STATUS: SOURCE VERIFIED                                     │
│ Issuer / source / checked date                               │
│ Eligibility: [exact issuer rule summary]                    │
│ Transferability: PERSONAL ONLY / NAMED BENEFICIARY / ...     │
│ Restrictions / territory / expiry                           │
│ Evidence [Open official terms]                               │
│ [Request re-check] [Edit] [Remove]                           │
└─────────────────────────────────────────────────────────────┘
```

## 5. Trip planner and matching
```text
┌─────────────────────────────────────────────────────────────┐
│ Plan an experience                                           │
│ Destination / dates / travelers / budget                     │
│ Which invited members are traveling?                         │
│ [Find eligible opportunities]                                │
├─────────────────────────────────────────────────────────────┤
│ MATCHED OPPORTUNITIES                                        │
│ Hotel offer — eligible for [named member]                    │
│ Why it matches / issuer source / checked date                │
│ Total price / taxes / cancellation / restrictions            │
│ Commission disclosure (if applicable)                       │
│ [View official booking]                                      │
├─────────────────────────────────────────────────────────────┤
│ Not eligible / not verified records are not used as access.  │
└─────────────────────────────────────────────────────────────┘
```

## 6. Family & trusted circle
```text
┌─────────────────────────────────────────────────────────────┐
│ Trusted circle                                               │
│ Invite person [email/link]                                   │
│ Shared with me / Shared by me                                │
│ Benefit / permitted purpose / expiry / consent status       │
│ [Revoke access]                                              │
│ Reminder: a relationship does not grant benefit eligibility.│
└─────────────────────────────────────────────────────────────┘
```

## UX requirements
- Every recommendation explains eligibility and evidence.
- Unknown eligibility never appears as confirmed.
- Sharing requires explicit consent and can be revoked.
- Commission and paid placements are disclosed.
- No credential or full payment-card fields.
- Display empty, loading, expired, revoked, disputed and error states.
- Use synthetic records in prototypes; never use real customer benefits in public screenshots.
