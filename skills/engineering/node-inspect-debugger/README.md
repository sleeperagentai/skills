# node-inspect-debugger

Debugs Node.js from the terminal with the built-in V8 inspector: `node inspect` for breakpoints, stepping, backtraces and evaluating expressions in a paused frame, or a scripted Chrome DevTools Protocol client for automated sessions, CPU profiles and heap snapshots. Reach for it when `console.log` is not getting you to the cause.

## Example prompts

- "`node cart.js` prints NaN instead of the discounted total. Break inside `applyCoupon` and show me what `rate` and `coupon` are."
- "Our dev server (PID 48213) hangs after a few requests. Attach the inspector to the running process and tell me which frame it is stuck in."
- "Run `src/app/foo.test.tsx` under the debugger with vitest and stop at line 42 of `src/app/foo.tsx`."

## Example output

```text
$ node inspect cart.js
Break on start in cart.js:12
>12 const cart = { subtotal: 80, couponCode: 'SPRING10' };
 13 const coupons = { spring10: { percentOff: 10 } };
 14 console.log(checkout(cart, coupons).total);
debug> sb('cart.js', 3)
debug> cont
break in cart.js:3
  1 function applyCoupon(cart, coupon) {
  2   const rate = coupon.percentOff / 100;
> 3   const discount = cart.subtotal * rate;
  4   return { ...cart, total: cart.subtotal - discount };
  5 }
debug> bt
#0 applyCoupon cart.js:3:24
#1 checkout cart.js:9:9
#2 (anonymous) cart.js:14:12
debug> exec rate
NaN
debug> exec coupon
{}
debug> exec cart.couponCode
'SPRING10'
```

Output of the first prompt above, from a real run (Node 26, trimmed: startup banner, source echo after `sb` and Node-internal stack frames removed). The cause it exposes: the cart's code is `SPRING10` but the coupon table key is `spring10`, so the lookup falls back to `{}` and `percentOff` is undefined.
