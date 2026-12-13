KK MONEY - 8 HISSES ME PASTE KARNE KE STEPS

Is zip me:
  kk-money.js        = poora app, ek file (123 KB)
  parts/1-of-8.txt   = pehla hissa
  ...
  parts/8-of-8.txt   = aakhri hissa

HISSE KAISE PASTE KARO (Cloudflare editor)
1. Cloudflare dashboard -> Workers & Pages -> Create -> Worker -> naam: kk-money.
2. "Edit code" kholo. Purana code hatao.
3. parts/1-of-8.txt ka poora text copy karo. Editor me paste karo.
4. Ctrl+End dabao. parts/2-of-8.txt paste karo.
5. Aise hi 3, 4, 5, 6, 7, 8 isi order me paste karo.
6. Total line 3545 honi chahiye.
7. Ek baar Deploy dabao.

PEHLE YE SET KARO
1. D1 -> Create -> kk-money-db.
   Worker -> Settings -> Bindings -> D1 Database -> Variable name: DB.
2. R2 -> Create bucket -> kk-money-files.
   Worker -> Settings -> Bindings -> R2 Bucket -> Variable name: FILES.
3. Worker -> Settings -> Variables and Secrets -> Secret:
   Name: ADMIN_PASSWORD, Value: apna password.
4. URL kholo: https://kk-money.<tumhara-name>.workers.dev
5. Login: alommashud546@gmail.com + ADMIN_PASSWORD.
   Login ke baad Settings me rate, min buy, USDT address check karo.

DHYAN DO
- ADMIN_PASSWORD set na ho to default password Admin@12345 chalta hai.
  Ise turant badal do.
- Database table app khud banati hai. SQL chalane ki zaroorat nahi.
- R2 ke liye Cloudflare par billing add karna pad sakta hai.
- Hisso ka order na badlo. Koi hissa chhoot gaya to code fail hoga.
