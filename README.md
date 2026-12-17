# نظام الفحص الوقائي للمعدات
### Preventive Inspection & Maintenance Dispatch — Proof of Concept

نظام رقمي يستبدل الفحص الورقي للمعدات الحرجة في المنشآت: الفني يمسح باركود الآلة، فتطلع بياناتها كاملة، ويعبّي قائمة فحص مبنية على المعايير. وإذا رصد عطل، النظام نفسه يوزّع البلاغ على فريق الصيانة بدون تدخل يدوي.

> البيانات المعروضة تخص **مستشفى تجريبي** لإثبات المفهوم فقط، والنظام قابل للتطبيق في أي منشأة عندها معدات تحتاج فحص دوري.

**جرّبه مباشرة:** https://hopvei2.github.io/preventive-inspection-system/  
اختر أي حساب تجريبي (الرمز لجميعها `1234`)، ويفتح على الجوال والكمبيوتر.

**تصميم وتطوير:** هاجر محمد المجلاد — Hajar Mohammed Almijlad

---

## الفكرة

بدأت الفكرة أثناء التدريب الصيفي، لما لاحظت إن فحص المولدات يتم على الورق: النتائج تضيع، ومتابعة الأعطال تعتمد على الاتصال الشخصي، وما فيه سجل واضح لكل آلة. هذا النظام يحوّل الدورة كاملة لدورة رقمية مؤتمتة.

## كيف يشتغل

1. **الجدولة:** مهام الفحص تنولد تلقائيًا حسب دورية كل نوع آلة (أسبوعي للمولدات، شهري للتكييف والمضخات)، وتنسند لفني الفحص الحاضر اللي عنده أقل مهام.
2. **المسح:** الفني يمسح باركود الآلة بالكاميرا، فتطلع بياناتها (الشركة، الموديل، الرقم التسلسلي، القدرة، الموقع). والإدخال اليدوي متاح مع تسجيل السبب.
3. **الفحص:** بنود حالة (سليم / يحتاج صيانة / عطل) وقراءات رقمية يحكم عليها النظام تلقائيًا حسب المدى المقبول. والصورة إجبارية عند تسجيل عطل.
4. **التوزيع التلقائي:**
   - **عطل (عاجل):** ينرسل لكل فنيي الصيانة الحاضرين والمتاحين في نفس اللحظة، وأول من يقبل يستلمه. وإذا ما قبل أحد خلال 5 دقائق، ينسند تلقائيًا للأقل مهام.
   - **يحتاج صيانة (مجدول):** ينسند مباشرة للفني الأقل مهام، مع موعد نهائي: 24 ساعة للبند الحرج و3 أيام للعادي.
5. **التنفيذ:** الفني يبدأ العمل ويغلق البلاغ بتقرير. ويقدر **يعلّق** البلاغ (بانتظار قطع غيار أو جهة متخصصة) فيتوقف العداد، أو **يعتذر** بسبب مكتوب فينتقل البلاغ تلقائيًا.
6. **السجل:** كل فحص وبلاغ ينحفظ في سجل الآلة.

## بلاغات الموظفين (خارج الجدولة)

- **مقدم الطلب** (أي موظف) يبلّغ عن مشكلة في المعدات اللي يغطيها الفريق: التكييف، المياه، الكهرباء الاحتياطية. يختار العَرَض بلغته (المكان ما يبرد، ضعف ضغط المياه...) بدون ما يعرف رقم الجهاز.
- **النظام يحدد الجهاز تلقائيًا** من المبنى، لأن كل جهاز مسجل عليه المباني اللي يخدمها. وإذا الجهاز قدام الموظف يقدر يمسح باركوده.
- بيانات المبلّغ (الاسم، الوظيفة، القسم، الرقم الوظيفي، التحويلة) تظهر لكل من يتعامل مع البلاغ.
- البلاغ يروح لـ**فني فحص** يتحقق من الجهاز في الموقع: يا يأكد العطل ويحوله لأمر عمل (عاجل أو مجدول)، يا يغلقه بسبب (لا يوجد عطل / بلاغ مكرر / استخدام خاطئ). والمبلّغ يتابع الحالة لحظة بلحظة.
- **الطارئ** (انقطاع الكهرباء والمولد ما اشتغل، انقطاع المياه بالكامل، توقف التكييف في منطقة حرجة) يتخطى التحقق ويروح مباشرة لفنيي الصيانة.
- **طلب فحص استثنائي:** الأدمن يطلب فحص جهاز معين (مثلًا بعد انقطاع كهرباء)، والنظام يوزعه على فنيي الفحص.

> النموذج الحالي يغطي المعدات الحرجة (مولدات، تكييف، مضخات)، والمنظومة مصممة بحيث تتوسع لكل أعمال الصيانة في المنشأة بإضافة تخصصات وفنيين لكل تخصص، بنفس منطق التوزيع والمتابعة.

## الأدوار

| الدور | المهام |
|---|---|
| فني الفحص | مسح الباركود، تعبئة قائمة الفحص، رصد الأعطال، التحقق من طلبات الخدمة |
| فني الصيانة | قبول البلاغات العاجلة، تنفيذ المهام المسندة، التعليق والإغلاق |
| مقدم الطلب | رفع طلب صيانة ومتابعة حالته |
| الأدمن | طلب فحص استثنائي، و**مراقبة**: الحضور، حالة الأجهزة، البلاغات المتأخرة والمعلّقة، مؤشرات الأداء |

## الحضور والورديات

التوزيع يعتمد على مين **حاضر فعليًا** حسب نظام البصمة، وجدول الورديات من الموارد البشرية (للعرض فقط). في هذا النموذج، الحضور **محاكاة** مع زر لتجربة بصمة الحضور والانصراف.

## مؤشرات الأداء

متوسط سرعة قبول البلاغ العاجل، متوسط زمن الإصلاح (MTTR)، نسبة الإنجاز في الموعد، ونقاط لكل فني تحدد "فني الشهر" لفريق الصيانة وفريق الفحص.

نقاط فني الفحص: الفحص في موعده +10، الفحص المبكر (قبل الموعد بيومين كحد أقصى، مرة وحدة لكل دورة) +5، قبول طلب عاجل +10 و+5 لو خلال دقيقتين، التحقق من طلب +5، والعطل اللي يأكد فني الصيانة إنه فعلي عند الإغلاق +10، والتأخير −5. والأدمن يشوف نسبة الفحص بالباركود مقابل اليدوي لكل فني. المكافأة نفسها قرار يرجع للمنشأة.

## الأجهزة في البيانات التجريبية

| النوع | الشركة والموديل |
|---|---|
| مولدات ديزل احتياطية | Cummins C500 D6 · Caterpillar C15 (60 Hz) |
| تكييف باكج سطحي | Zamil PS240 · Zamil PS180 · Carrier 50TJM-24 Desert Master |
| منظومات رفع ضغط | Grundfos Hydro MPC-E 3 CR 32 · Hydro MPC-S 2 CR 32 |

الأرقام التسلسلية افتراضية. ملف `Machine-Barcodes.pdf` فيه باركود QR لكل آلة للتجربة، وباركود إضافي لجهاز غير مسجل لتجربة الإضافة من حساب الأدمن.

## مصادر بنود الفحص

- **المولدات:** بنود الفحص الأسبوعي حسب NFPA 110 (البند 8.4.1).
- **التكييف:** بنود الصيانة الدورية من دليل Zamil لسلسلة PS.
- **المضخات:** بنود الفحص من تعليمات Grundfos لمنظومات رفع الضغط.
- بعض الحدود الرقمية (جهد الخرج ±5%، جهد البطاريات، حرارة هواء الإمداد) قيم شائعة وقابلة للتعديل من "قوائم الفحص".

## التقنية

- ملف واحد `index.html` (HTML و CSS و JavaScript)، بواجهة عربية للجوال.
- قراءة الباركود: [ZXing](https://github.com/zxing-js/library)، وتوليد QR لملف الباركود.
- التخزين: محلي على الجهاز افتراضيًا، أو قاعدة بيانات Firebase Firestore عند لصق إعدادات المشروع في `FIREBASE_CONFIG` داخل الملف، فتصير البيانات مشتركة بين الأجهزة.

## تطوير مستقبلي

- ربط فعلي مع IBM Maximo ونظام الحضور بالبصمة.
- حسابات حقيقية وصلاحيات وقواعد حماية للبيانات.
- العمل بدون إنترنت في المواقع ضعيفة التغطية.

---

## English summary

A mobile-first, Arabic proof-of-concept that replaces paper-based preventive inspections. Inspectors scan a machine's QR code to pull its nameplate data and complete a standards-based checklist (NFPA 110 for generators, manufacturer guidance for AC units and booster pumps). Faults are dispatched automatically: **urgent** issues are broadcast to all present, available technicians and the first to accept owns the job, with auto-assignment after a 5-minute timeout. **Scheduled** issues go straight to the least-loaded technician with an SLA due date. Any employee can report a problem with covered equipment (AC, water, standby power) by picking a plain-language symptom; the system resolves the serving asset from the building, and the reporter's identity is attached. An inspector verifies it on site and either converts it to a work order or closes it with a reason, while emergencies (power loss with generator failure, total water loss, AC failure in a critical area) go straight to maintenance. The scope is deliberately equipment-only and designed to extend to all facility trades. Admins can request ad-hoc inspections of a specific asset. Inspectors earn points for on-time and early inspections, quick acceptance, and faults later confirmed as real by maintenance. Technicians can put a job on hold (parts or specialist vendor) to pause the clock, or decline with a written reason. The admin role is monitor-only: attendance (simulated biometric feed), asset status, overdue and on-hold work orders, and team KPIs (acceptance speed, MTTR, on-time rate).

Demo data represents a fictional hospital. Demo accounts use PIN `1234`. Serial numbers are fictional.

**Live demo:** https://hopvei2.github.io/preventive-inspection-system/

---

## الملكية والحقوق | Copyright

© 2026 هاجر محمد المجلاد (Hajar Mohammed Almijlad). جميع الحقوق محفوظة.

فكرة النظام وتصميمه ومنطق التوزيع وواجهاته من عمل هاجر محمد المجلاد. يُسمح بتصفح الكود وتجربة النسخة التجريبية، ولا يجوز نسخ المشروع أو إعادة نشره أو استخدامه تجاريًا، كليًا أو جزئيًا، بدون إذن كتابي مسبق منها. التفاصيل في ملف [LICENSE](LICENSE).

© 2026 Hajar Mohammed Almijlad. All rights reserved. The concept, design, dispatch logic and interface are the original work of Hajar Mohammed Almijlad. You may view the source and try the live demo; copying, redistribution or commercial use, in whole or in part, requires her prior written permission. See [LICENSE](LICENSE).
