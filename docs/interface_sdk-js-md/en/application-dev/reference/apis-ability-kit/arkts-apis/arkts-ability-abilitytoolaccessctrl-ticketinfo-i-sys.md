# TicketInfo (System API)

```TypeScript
interface TicketInfo
```

Indicates the ticket information.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-interface TicketInfo--><!--Device-abilityToolAccessCtrl-interface TicketInfo-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## challenge

```TypeScript
challenge: string
```

Challenge value, which is used to verify the validity of a ticket.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TicketInfo-challenge: string--><!--Device-TicketInfo-challenge: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## message

```TypeScript
message: string
```

Ticket message, which is used to transfer authorization information, prompt information, and status description.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TicketInfo-message: string--><!--Device-TicketInfo-message: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## ticket

```TypeScript
ticket: string
```

Ticket character string, which is used for permission verification.

**Type:** string

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TicketInfo-ticket: string--><!--Device-TicketInfo-ticket: string-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
