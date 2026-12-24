# TicketParams

```TypeScript
interface TicketParams
```

Indicates the parameter for generating a ticket. All fields are optional. Use the default values for the fields that are not transferred.

**Since:** 26.1.0

<!--Device-abilityToolAccessCtrl-interface TicketParams--><!--Device-abilityToolAccessCtrl-interface TicketParams-End-->

**System capability:** SystemCapability.Security.Asset

## Modules to Import

```TypeScript
import { abilityToolAccessCtrl } from '@kit.AbilityKit';
```

## ticketExpireTimeMs

```TypeScript
ticketExpireTimeMs?: number
```

Ticket expiration time, in milliseconds. The value ranges from 1 to 60000(60 seconds). The default value is 10000.

**Type:** number

**Since:** 26.1.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-TicketParams-ticketExpireTimeMs?: long--><!--Device-TicketParams-ticketExpireTimeMs?: long-End-->

**System capability:** SystemCapability.Security.Asset
