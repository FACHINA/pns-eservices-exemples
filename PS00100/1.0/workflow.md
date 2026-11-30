# PS00100 – Réservation de tickets WeLove Eya (version 1.0)

Acteurs : usager (CITIZEN), Service Billetterie (`GRP_ACC_ASIN_SB`), Chef Service (`GRP_ACC_ASIN_CS`), Équipe Technique (`GRP_ACC_ASIN_ET`), Direction (`GRP_ACC_ASIN_DG`). `GRP_ACC_ALL` sur toutes les actions.

## Parcours usager

```mermaid
flowchart TD
  ST[start<br/>start] --> PD[prefill-applicant-contact<br/>person-data]
  PD --> T[reservation-type-choice<br/>ui]
  T -- INDIVIDUAL --> I1[individual-ticket-selection<br/>ui]
  T -- GROUP --> G1[group-reservation-info<br/>ui]
  I1 -- goToSessionSelection --> RP[route-ticket-price<br/>hardcoded-data]
  I1 -- returnToReservationTypeChoice --> T
  RP -- STANDARD --> PS[set-price-standard<br/>hardcoded-data 5000]
  RP -- VIP --> PV[set-price-vip<br/>hardcoded-data 15000]
  PS --> SE[session-selection<br/>ui]
  PV --> SE
  G1 -- goToSessionSelection --> SE
  G1 -- returnToReservationTypeChoice --> T
  SE -- goToApplicantInformationInput --> AP[applicant-information-input<br/>ui]
  SE -- goToAttendeesInput --> AT[attendees-input<br/>ui]
  SE -- returnToIndividualTicketSelection --> I1
  SE -- returnToGroupReservationInfo --> G1
  AT -- goToApplicantInformationInput --> AP
  AT -- returnToSessionSelection --> SE
  AP -- goToReservationOverview --> OV[reservation-overview<br/>ui]
  AP -- returnToSessionSelection --> SE
  AP -- returnToAttendeesInput --> AT
  OV -- goToPaymentProcess --> PAY[payment-fedapay<br/>genericpayment]
  OV -- setPaymentToFalse --> NP[set-payment-false<br/>hardcoded-data]
  OV -- returnToApplicantInformationInput --> AP
  PAY -- PAYMENT_FAILED --> PAY
  PAY --> PT[set-payment-true<br/>hardcoded-data]
  PT -- INDIVIDUAL --> GS[generate-reservation-summary<br/>gen-document]
  PT -- GROUP --> GP[generate-paid-reservation-summary<br/>gen-document]
  NP --> GS
  GS --> SF[share-files<br/>share-files]
  SF --> SMS[citizen-submitted-notification<br/>notification]
  SMS --> EM[citizen-submitted-reservation-email<br/>email]
  EM --> EO[official-new-reservation-email<br/>email]
  EO --> R{{REQUESTED<br/>main · Service Billetterie}}
  GP --> EP[citizen-paid-reservation-email<br/>email]
  EP --> PAID{{PAID<br/>main · Service Billetterie}}
```

## Circuit de traitement

```mermaid
flowchart TD
  R{{REQUESTED<br/>Service Billetterie}} --> CL[clear-ticketing-service-decision<br/>blacklist]
  U{{UPDATED<br/>Service Billetterie}} --> CL
  PAID{{PAID<br/>Service Billetterie}} --> CL
  CL --> SB[official-ticketing-service-decision<br/>ui]
  SB --> GSB[generate-ticketing-service-summary<br/>gen-document]
  GSB -- VALID_FOR_ESTIMATION --> AE{{ANALYSED_FOR_ESTIMATION<br/>Chef Service}}
  GSB -- VALID_FOR_REVIEW --> AR{{ANALYSED_FOR_REVIEW<br/>Chef Service}}
  GSB -- RETURN_TO_CITIZEN --> ER[citizen-returned-reservation-email<br/>email]

  AE --> CE[official-service-head-estimation-decision<br/>ui]
  CE --> GCE[generate-service-head-estimation-summary<br/>gen-document]
  GCE -- VALID_FOR_PAYMENT --> EPR[citizen-payment-request-email<br/>email]
  GCE -- RETURN_TO_CITIZEN --> ER
  GCE -- REJECT --> EJ[citizen-rejected-reservation-email<br/>email]
  EPR --> WP{{WAITING_FOR_PAYMENT<br/>usager}}
  WP --> PO[payment-overview<br/>ui]
  PO --> PAY[payment-fedapay → set-payment-true → … → PAID]

  AR --> CR[official-service-head-review-decision<br/>ui]
  CR --> GCR[generate-service-head-review-summary<br/>gen-document]
  GCR -- VALID_FOR_TREATMENT --> RV{{REVIEWED<br/>Équipe Technique}}
  GCR -- RETURN_TO_CITIZEN --> ER

  RV --> TE[official-technician-decision<br/>ui]
  TE --> GTE[generate-technician-summary<br/>gen-document]
  GTE -- VALID_FOR_CONTROL --> TR{{TREATED<br/>Chef Service}}

  TR --> CC[official-service-head-control-decision<br/>ui]
  CC --> GCC[generate-service-head-control-summary<br/>gen-document]
  GCC -- VALID_FOR_APPROVAL --> CT{{CONTROLLED<br/>Direction}}
  GCC -- RETURN_TO_TREATMENT --> RV

  CT --> DD[official-direction-decision<br/>ui]
  DD --> GDD[generate-direction-summary<br/>gen-document]
  GDD -- APPROVE --> EA[citizen-approved-reservation-email<br/>email]
  GDD -- RETURN_TO_CONTROL --> TR
  GDD -- REJECT --> EJ
  EA --> AP{{APPROVED<br/>final · accept}}
  EJ --> RJ{{REJECTED<br/>final · reject}}
  ER --> WU{{WAITING_FOR_UPDATE<br/>usager}}
```

## Mise à jour par l'usager

```mermaid
flowchart TD
  WU{{WAITING_FOR_UPDATE<br/>usager}} --> UI[reservation-update-initial-step<br/>ui]
  UI -- GROUP --> UA[update-attendees-input<br/>ui]
  UI -- INDIVIDUAL --> UP[update-applicant-information-input<br/>ui]
  UA -- goToApplicantInformationInput --> UP
  UA -- returnToSessionSelection --> UI
  UP -- goToReservationOverview --> UO[reservation-update-overview<br/>ui]
  UP -- returnToAttendeesInput --> UA
  UP -- returnToSessionSelection --> UI
  UO -- goToGenerateReservationUpdatedSummary --> GU[generate-reservation-updated-summary<br/>gen-document]
  UO -- returnToApplicantInformationInput --> UP
  GU --> EU[citizen-updated-reservation-email<br/>email]
  EU --> EO[official-updated-reservation-email<br/>email]
  EO --> U{{UPDATED<br/>Service Billetterie}}
```
