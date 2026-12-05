# AuthEventKey

```TypeScript
type AuthEventKey = 'result' | 'tip'
```

Defines the keyword of the authentication event type. It is used as a parameter of [on](arkts-userauthentication-userauth-authinstance-i.md#on).

It consists of the fields in **Type** in the following table.

**Since:** 9

**Deprecated since:** 11

<!--Device-userAuth-type AuthEventKey = 'result' | 'tip'--><!--Device-userAuth-type AuthEventKey = 'result' | 'tip'-End-->

**System capability:** SystemCapability.UserIAM.UserAuth.Core

| Type | Description |
| --- | --- |
| 'result' | When the first parameter of the [on](arkts-userauthentication-userauth-authinstance-i.md#on) interface is result: [callback](arkts-userauthentication-userauth-authevent-i.md#callback) Callback to return the authentication result. |
| 'tip' | When the first parameter of the [on](arkts-userauthentication-userauth-authinstance-i.md#on) interface is tip: [callback](arkts-userauthentication-userauth-authevent-i.md#callback) Callback to return the prompt information in the authentication operation. |
