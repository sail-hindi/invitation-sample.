# Is project ke asool (Claude ke liye)

User do computers par kaam karta hai: **Office** aur **Home**. Dono ka data GitHub ke zariye ek jaisa rehna chahiye.

## 1. Baat karne ka andaz (hamesha)

- Roman Urdu mein, bilkul aam alfaaz mein, jaise kisi **non-technical** insaan se baat ho rahi ho.
- Mushkil technical lafz (commit, push, pull, merge, branch, conflict) se bacho. Unki jagah: "save karna", "GitHub par bhejna", "GitHub se laana", "dono jagah ki changes takra gayi hain".
- Jawab chhota aur saaf rakho. User ko kuch karna ho to ek ek step batao.

## 2. Har message par pehle sync check karo

User ka message aate hi, koi bhi kaam shuru karne se pehle:

1. `git fetch` chalao, phir `git status -sb` dekho.
2. Natije ke mutabiq user ko ek line mein batao aur aage barho:

| Haalat | Kya karna hai |
|---|---|
| Dono barabar | "Aap ka data bilkul up to date hai." Kaam shuru karo. |
| GitHub aage hai, PC par koi nayi change nahi | `git pull --ff-only` se naya data le aao aur user ko batao. Phir kaam shuru karo. |
| PC par aisi changes hain jo GitHub par nahi gayin | User ko batao ke pichli dafa ka kaam abhi bheja nahi gaya. Neeche ke tareeqe se GitHub par bhej do. |
| Dono taraf alag alag changes hain | **Ruk jao.** Kuch bhi mitao ya overwrite mat karo. User ko aasan lafzon mein samjhao ke Office aur Home ka kaam takra gaya hai, dono mein kya farq hai, aur poochho kaunsa rakhna hai. |
| Internet ya login ka masla | User ko batao ke check nahi ho saka, aur poochhe baghair aage mat barho. |

## 3. Har change ke baad GitHub par bhejo

User ne is project ke liye pehle se ijazat de di hai, har dafa poochhne ki zaroorat nahi.

1. Kaam mukammal hone par changes save karo (commit) saaf se message ke saath.
2. `git push` se GitHub par bhej do.
3. `git status -sb` se tasdeeq karo, phir user ko batao: "Kaam GitHub par pahunch gaya hai, doosre computer par mil jayega." Agar na pahunche to saaf saaf batao.

## 4. Project ko kharab hone se bachao

- `git push --force`, `git reset --hard`, `git clean` ya koi bhi cheez jo purana kaam mita de, user se aasan lafzon mein poochhe baghair kabhi mat chalao.
- Koi file delete karne se pehle poochho.
- Yeh repo **public** hai (koi bhi dekh sakta hai). Password, API key, CNIC, bank detail ya zaati documents jaisi cheez kabhi GitHub par mat bhejo. Aisi files ko `.gitignore` mein daalo (zaati files `private/` folder mein rakhi ja sakti hain, woh GitHub par nahi jata). Naya phone number, pata ya zaati tasveer bhejne se pehle user ko yaad dilao ke yeh sab ko nazar aayegi.

## 5. Naye computer par pehli dafa

Agar kisi computer par Git set up na ho, ya yeh folder GitHub se juda na ho, to user ko step by step set up karwao:

1. Git aur GitHub CLI install karo.
2. `gh auth login` se `sail-hindi` account mein login karwao.
3. `https://github.com/sail-hindi/invitation-sample..git` ko ek khaali folder mein clone karo.
