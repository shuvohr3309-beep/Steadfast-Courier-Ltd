STEADFAST INSPECTION PORTAL — FINAL v6.6.0

প্যাকেজের ফাইল:
1) index.html — GitHub Pages-এর root folder-এ আগের index.html-এর জায়গায় upload করুন।
2) Steadfast_Inspection_Portal_FINAL_v6.6.0.html — একই HTML-এর named copy।
3) Steadfast_Info_Excel_Fleet_Import_11893.json — Admin > Add Vehicle > Excel Fleet Import থেকে ব্যবহার করুন।
4) Existing_v6.5.0_Fleet_Privacy_Migration.sql — শুধু তখনই চালাবেন যদি এই পূর্ববর্তী migration আগে চালানো না হয়ে থাকে এবং আপনার base schema/RBAC প্রস্তুত থাকে। এটি পুনরায় চালাবেন না যদি আগেই সফলভাবে প্রয়োগ করা হয়ে থাকে।
5) Steadfast_v6.6.0_Monthly_Police_Bill_RLS_Import_Migration.sql — আগের Base Schema ও User Data Privacy/RBAC migration সফলভাবে প্রয়োগ করা থাকলে Supabase SQL Editor-এ একবার চালান।

নতুন ফিচার:
- Battery KPI: Available + Missing + Not Recorded = Fleet Registry Total.
- Monthly Police Bill CSV/JSON bulk import (Month, Name, Amount আবশ্যক)।
- Monthly Police Bill Dashboard Total/Paid/Due cards.
- Monthly Police Bill user-wise access: নিজের রেকর্ড; Admin সব; অন্যের রেকর্ড দেখতে Admin-এর data_access.monthly-police-bill permission প্রয়োজন।
- Sign-in/Settings version একই কেন্দ্রীয় v6.6.0; Footer copyright year browser year থেকে auto-update।

গুরুত্বপূর্ণ:
- Monthly Police Bill import file আলাদা CSV বা JSON হতে পারে; fleet JSON নিজে Police Bill rows নয়।
- SQL চালানোর আগে Supabase backup নিন। SQL migration live database-এ চালানো হয়নি।
- Existing SQL/RBAC policies, Supabase credentials এবং GitHub deployment এখানে live পরীক্ষা করা হয়নি।
- Existing files/records মুছে ফেলার কোনো নির্দেশ এই package-এ নেই।
