This version uses API version `2026-03-25.dahlia`. If the format of this API version looks new to you, see our new [API release process](https://stripe.com/blog/introducing-stripes-new-api-release-process).

Please review our API changelog for 2026-03-25.dahlia to understand all the breaking changes to the Stripe API, the reasons behind them and potential alternatives.

The Node SDK specific changelog for v22 has the corresponding changes in the SDKs as well as SDK specific breaking changes.

Before v22.0.0, we maintained TypeScript types in a separate folder. In v22.0.0, we started generating most of our types using the TypeScript compiler instead of internal tooling.

As part of this change, we adjusted how our CommonJS worked. While CJS is still supported, we highly recommend updating your integration to use ES modules, the modern packaging standard. Stripe packages support both importing systems today but we will move away from supporting CJS imports in the future. 

```javascript
// CJS Import (Old)
const stripe = require("stripe");
const stripeClient = new Stripe('sk_test...');

// ESM Import (Recommended)
import Stripe from "stripe";
```

## Breaking changes:

### 1\. types/ directory is removed \- TypeScript types are now inline with the TypeScript files

If you use `/// <reference types="stripe" />` directives pointing at the old types/path, remove them – they are no longer needed. TypeScript will resolve types automatically from the exports map.

### 2\. Stripe is now a proper ES6 class (not a factory function)

The internal `createStripe()` factory function is replaced by an exported class Stripe. This is largely transparent, but has implications:

* `new Stripe(“sk_test”)` is required.   
  * Calling `Stripe(“sk_test..”)` without `new` still works for CJS (the wrapper handles it), but the preferred pattern is `new Stripe(key, config)`.  
* `instanceof Stripe` now works correctly.

```javascript
// Before
const stripeClient = Stripe("sk_test_...");

// After
const stripeClient = new Stripe("sk_test_...");
```

### 3\. Stripe.StripeContext is no longer exported as a type

If you reference the `StripeContext` type from the Stripe namespace, you should now use `StripeContextType`:

```javascript
// Before
const context: Stripe.StripeContext = new Stripe.StripeContext();
// After
const context: Stripe.StripeContextType = new Stripe.StripeContext();
```

### 4\. Stripe.errors.StripeError type usage changed

The type of Stripe.errors.StripeError is now the class constructor itself, not an instance type. If you were using it as a type for error instances:

```javascript
// Before
let err: Stripe.errors.StripeError;

// After
let err: typeof Stripe.errors.StripeError;
// Or more simply, use InstanceType:
let err: InstanceType<typeof Stripe.errors.StripeError>;
// Or ErrorType
let err: Stripe.ErrorType;
```

### 5\. CJS Imports

The CJS entry point no longer exports .default or .Stripe as separate properties. The export is just the constructor wrapper itself:

```javascript
// CJS Import (Old)
const Stripe = require("stripe");

// Also worked:
const Stripe = require('stripe').Stripe;
const Stripe = require('stripe').default;

// After
const Stripe = require('stripe');
const StripeClient = new Stripe('sk_test..');
// .Stripe and .default are no longer available
```