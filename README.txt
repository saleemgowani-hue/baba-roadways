BABA ROADWAYS - LR, CHALLAN AUR HISAB SOFTWARE
SSG Softech Solution

LAPTOP PAR CHALANE KE STEPS (Windows)
1. Python 3.10 ya naya install karein (python.org) - "Add Python to PATH" zaroor tick karein.
2. ZIP extract karein, run.bat par double-click karein. Pehli baar internet chahiye (2-5 minute).
3. Notepad khulega: GEMINI_API_KEY daalkar save karein (sirf voice ke liye chahiye).
4. Browser mein http://localhost:8501 khulega. Pehli baar apna password banayein.
5. "Shortcut to Desktop.bat" se desktop par icon ban jaata hai. Uske baad folder ko kahin aur na hatayein.

PEHLI BAAR YE CHECK KAREIN (Company Details page)
- Pehla G.R. No.: 6328 rakha hai (challan ki photo mein aakhri GR 6327 thi). Pehla Challan No.: 3643.
- Transport Enrolment No.: 09EMCPM1933A1ZE (LR par mohar wala naya number; purana kata hua tha).
- Statical (S.C.) har naye LR mein 30 pehle se aata hai. LR par 50 karna ho to wahin badal dein.
- Bank details, email aur digital signature copy mein nahi the. Bill par chahiye to bharein.

NAYA LR (G.R.)
- Mic mein bolein, voice file daalein, ya haath se bharein. Naam Hindi mein chahiye ya English mein, upar chunein.
- Consignor, Consignee, From, To ke dropdown purani LR se bharte hain.
- Rate daalte hi Freight = Nag x Rate (ya KG / Ton x Rate). Grand Total = Freight + Handling + Statical + P.F. + G.S.T.
- Paid / To Pay / To Be Billed: rakam LR ke sahi khane mein chhapti hai.
- Truck No. LR mein bharna zaroori nahi, challan banate hi apne aap lag jaata hai.
- Kaagaz: A4 par 2 copy (Driver + Consignor), A4 par 1 badi copy, ya A5.

CHALLAN
- "🚚 Challan": truck number likhein (driver, owner pichhle challan se aa jaate hain), phir GR jodein:
  number likhkar (6320, 6326, 6259-6267), ya "Saari baaki GR", ya "Sirf isi To wali".
- Ek GR do challan mein nahi ja sakti. Jis GR ka challan nahi bana wo "baaki" mein dikhti hai.
- Nag, weight, bhada, labour, S.C., P.F. ka jod apne aap. GR zyada hon to agle page par "pichhla jod" aata hai.
- Gaadi bhada, P.F., labour aur advance yahin likhein. Ye Profit Report aur Cash Book mein apne aap jaate hain.
- "🗂️ Saved Challan": khojein, badlein, PDF, Excel, Print, Delete.

HISAB
- "💸 Kharcha / Payment": diesel, salary, toll waghera; party se aaya payment; gaadi wale ko diya payment.
- "Paid" LR ka paisa booking ke din mila maana jaata hai, uski alag entry na karein.
- "📖 Khata": kis party se kitna lena, kis gaadi ko kitna dena. Party ka statement PDF / Excel.
  To Pay = Consignee ke naam, Paid / TBB = Consignor ke naam. LR mein "Bhada kaun dega" se badal sakte hain.
- "💰 Profit Report": truck-wise, trip-wise, kharcha, salary, cash book. Profit = Bhada - Kharcha.
- "🚛 Truck Report": gaadi number chunein - kaunse challan, kya maal, kitna bhada, kharcha, profit.

BAAKI
- Bill (ek ya kai LR ka), Saved Bills, Parties, LR Register, Reports, Password.
- Delete: LR kisi bill / challan / payment mein ho to pehle wahan se hatayein, tabhi delete hogi.
- Backup: hafte mein ek baar zaroor lein.
- Data lr.db file mein hai. Update karte waqt sirf app.py badlein; lr.db, signature.png, stamp.png, .streamlit ko na chhedein.

ONLINE CHALANA HO (Streamlit Cloud)
- Saari files aur fonts, .streamlit, .github folder GitHub par daalein. secrets.toml aur lr.db kabhi nahi.
- SUPABASE_SETUP.txt karein. Table ka naam: lr_baba
- App ka naam baba-roadways rakhein; alag ho to keep_awake.py mein link badlein.
- Company Details mein "App ka online link" bharein, tab QR scan karne par LR khulegi.
- Software band / chalu: Secrets mein SOFTWARE_ACCESS = "off" / "on"
