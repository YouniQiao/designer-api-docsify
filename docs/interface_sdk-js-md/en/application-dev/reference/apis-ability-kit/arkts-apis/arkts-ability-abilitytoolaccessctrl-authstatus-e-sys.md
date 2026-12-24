# AuthStatus (System API)

```TypeScript
enum AuthStatus
```

Enumerated authorization status.

**Since:** 26.0.0

<!--Device-abilityToolAccessCtrl-enum AuthStatus--><!--Device-abilityToolAccessCtrl-enum AuthStatus-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## AUTHORIZED

```TypeScript
AUTHORIZED = 2
```

Authorized.

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatus-AUTHORIZED = 2--><!--Device-AuthStatus-AUTHORIZED = 2-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## FORBIDDEN

```TypeScript
FORBIDDEN = 1
```

Authorization is prohibited.

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatus-FORBIDDEN = 1--><!--Device-AuthStatus-FORBIDDEN = 1-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## REMOTE_RESTRICTED

```TypeScript
REMOTE_RESTRICTED = 4
```

Remote First, permissions cannot be granted in remote authorization scenarios.

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatus-REMOTE_RESTRICTED = 4--><!--Device-AuthStatus-REMOTE_RESTRICTED = 4-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## REQUIRE_AUTH

```TypeScript
REQUIRE_AUTH = 0
```

Requires authorization.

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatus-REQUIRE_AUTH = 0--><!--Device-AuthStatus-REQUIRE_AUTH = 0-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.

## RESTRICTED

```TypeScript
RESTRICTED = 3
```

The current authorization is denied due to system or policy restrictions.

**Since:** 26.0.0

**Model restriction:** This API can be used in both the stage model and FA model.

<!--Device-AuthStatus-RESTRICTED = 3--><!--Device-AuthStatus-RESTRICTED = 3-End-->

**System capability:** SystemCapability.Security.Asset

**System API:** This is a system API.
