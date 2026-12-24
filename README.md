# 🕶️ SALES-TERMINATOR

![A tiny customer says "I want to cancel my order." Cartoon Arnold presses the calculator on his belt, a trapdoor opens, and he says "They won't be back."](sales-terminator.gif)

Everyone is vibe coding the next Salesforce. So I did too.

**In Arnold Schwarzenegger quotes.**

It is written entirely in [ArnoldC](https://github.com/lhartikk/ArnoldC), a real programming language. ArnoldC cannot store text, so this is a CRM that does not know your customers' names.

## Features

| Type | What happens |
|---|---|
| `1` | A customer is acquired. |
| `2` | `Customer terminated. They won't be back.` |
| `3` | Quarterly report, with a forecast for investors. We multiply by 10. |
| `4` | Find a customer: `Name: unknown. Email: unknown. Status: still paying.` |
| `0` | `Hasta la vista, baby.` |

## IT'S SHOWTIME

You need Java.

```
git clone https://github.com/volkodavs/sales-terminator.git
cd sales-terminator
curl -L -o ArnoldC.jar https://lhartikk.github.io/ArnoldC.jar
java -jar ArnoldC.jar crm.arnoldc
java crm
```

If the compiler prints nothing, it worked.

## Known weaknesses

- **It forgets everything when you quit.** Total recall is a different movie.
- **It does not know who left.** It subtracts the average customer and moves on.
- **Type a letter and it crashes.** Numbers only.
- **One number at a time.** Paste several lines at once and it loses some of them.

## FAQ

**Is it better than Salesforce?**
It loads faster.

**Is it GDPR compliant?**
It stores no names, no emails and nothing after you quit. You tell me.

**Can I cancel?**
Please stand on the marked area.

## Contributing: COME WITH ME IF YOU WANT TO COMMIT

1. Fork this repo and create a branch.
2. Change `crm.arnoldc`. All the logic stays in ArnoldC. No escaping to a sensible language.
3. Compile it and try every menu option, including the wrong ones:
   ```
   java -jar ArnoldC.jar crm.arnoldc && java crm
   ```
4. Open a pull request. Say what you changed and paste the output.

Found a bug or have an idea? [Open an issue](https://github.com/volkodavs/sales-terminator/issues).

**Good first missions**

- Let the user say how much the leaving customer was paying, instead of using the average.
- Add an "upgrade customer" command that raises the revenue.
- Add more quotes. There are never enough quotes.

**Before you start**

- ArnoldC only has whole numbers. No text, no decimals, no lists.
- Do not write a number above 32767 in the code. The compiler silently turns it into a different one.
- The keywords are listed in the [ArnoldC wiki](https://github.com/lhartikk/ArnoldC/wiki/ArnoldC).

## License

[MIT](LICENSE). If it breaks, `TALK TO THE HAND`.

---

A fan-made parody. Not affiliated with Arnold Schwarzenegger, the Terminator films or Salesforce.
