# Urdu Glossary: Technical Terms & Translations
**اردو لغت: تکنیکی اصطلاحات اور ترجمے**

This document provides Urdu translations and explanations for difficult technical terms used throughout the interview preparation system.

---

## 📚 How to Use This Glossary

Each term includes:
1. **English Term** - The technical term
2. **Urdu Translation** - براہ راست ترجمہ
3. **Urdu Explanation** - تفصیلی وضاحت
4. **Example Context** - کہاں استعمال ہوتا ہے

---

## 🐍 PYTHON FUNDAMENTALS

### Bytecode
**Urdu**: بائٹ کوڈ / درمیانی کوڈ  
**Explanation**: جب پائتھن کوڈ چلتا ہے تو سب سے پہلے سورس کوڈ کو بائٹ کوڈ میں تبدیل کیا جاتا ہے۔ یہ ایک درمیانی شکل ہے جو پائتھن ورچوئل مشین سمجھ سکتی ہے۔  
**سادہ الفاظ میں**: آپ کا پائتھن کوڈ → بائٹ کوڈ → کمپیوٹر چلاتا ہے

### Virtual Machine (VM)
**Urdu**: ورچوئل مشین / مجازی کمپیوٹر  
**Explanation**: ایک ایسا پروگرام جو کمپیوٹر کو بغیر کسی حقیقی ہارڈویئر کے سمجھتا ہے۔ پائتھن VM بائٹ کوڈ کو پڑھ کر کام انجام دیتا ہے۔

### Global Interpreter Lock (GIL)
**Urdu**: عمومی شارح قفل / گلوبل قفل  
**Explanation**: پائتھن میں ایک قفل ہے جو یقینی بناتا ہے کہ ایک وقت میں صرف ایک تھریڈ کام کر سکتی ہے۔ یہ میموری کو محفوظ رکھتا ہے لیکن رفتار کم کرتا ہے۔

### Thread (سلسلہ)
**Urdu**: تھریڈ / سلسلہ / رستہ  
**Explanation**: ایک پروگرام میں متوازی کام کرنے کا طریقہ۔ مثلاً جب آپ ڈاؤن لوڈ کرتے ہیں تو یہ باقی کام میں رکاوٹ نہیں ڈالتا۔

### Reference Counting
**Urdu**: حوالہ گنتی / ریفرنس شمار  
**Explanation**: پائتھن ہر چیز کو ٹریک کرتا ہے کہ کتنے متغیرات اسے استعمال کر رہے ہیں۔ جب کوئی نہیں رہتا تو وہ چیز حذف ہو جاتی ہے اور میموری خالی ہو جاتی ہے۔

### Garbage Collection
**Urdu**: کوڑے کی صفائی / خودکار صفائی  
**Explanation**: پائتھن خود بخود غیر ضروری چیزوں کو حذف کر دیتا ہے۔ اگر کوئی چیز کسی کے کام نہیں آ رہی تو وہ خود بخود ختم ہو جاتی ہے۔

### Asynchronous (Async)
**Urdu**: غیر متوالی / متوازی  
**Explanation**: کام کرنے کا طریقہ جہاں آپ کو ایک کام ختم ہونے کا انتظار نہیں کرنا پڑتا۔ دوسرے کام کی شروعات کر سکتے ہیں۔

### Event Loop
**Urdu**: واقعات کا لوپ / ایونٹ حلقہ  
**Explanation**: ایک ایسا نظام جو مختلف کاموں کو سنبھالتا ہے۔ جب ایک کام رک جاتا ہے (مثلاً انتظار کرتے ہوئے) تو دوسرا کام شروع کرتا ہے۔

---

## ⚡ FASTAPI & BACKEND

### API (Application Programming Interface)
**Urdu**: ایپلیکیشن پروگرامنگ انٹرفیس / رابطہ  
**Explanation**: ایک طریقہ جس سے دو پروگرام ایک دوسرے سے بات کرتے ہیں۔ مثلاً ویب سائٹ سرور سے معلومات مانگتی ہے۔

### REST API
**Urdu**: ریسٹ / وسیلہ پر مبنی انٹرفیس  
**Explanation**: API بنانے کا ایک معیاری طریقہ۔ GET (لینا)، POST (بھیجنا)، PUT (بدلنا)، DELETE (حذف کرنا) - یہ چار طریقے ہیں۔

### Endpoint
**Urdu**: اختتام نقطہ / سرے کا رسته  
**Explanation**: API کا ایک مخصوص رسته۔ مثلاً `/api/users` ایک endpoint ہے جو صارفین کی معلومات دیتا ہے۔

### HTTP Methods
**Urdu**: HTTP طریقے / http کے ڈاک  
**Explanation**: 
- GET: معلومات لینا
- POST: نئی معلومات بھیجنا
- PUT: موجودہ معلومات بدلنا
- DELETE: معلومات حذف کرنا

### Status Code
**Urdu**: حالت کوڈ / جواب کوڈ  
**Explanation**: سرور جو نمبر بھیجتا ہے وہ بتاتا ہے کہ کیا ہوا:
- 200 = ٹھیک ہے
- 404 = نہیں ملا
- 500 = خرابی

### Dependency Injection
**Urdu**: انحصار داخل کرنا / ضرورت فراہم کرنا  
**Explanation**: ایک طریقہ جہاں فنکشن کو وہ چیزیں خود بخود دی جاتی ہیں جن کی اسے ضرورت ہے۔

### Validation
**Urdu**: تصدیق / درستگی کی جانچ  
**Explanation**: یقینی بنانا کہ موصول ہونے والی معلومات صحیح ہے۔ مثلاً ای میل کو @ سے چیک کرنا۔

### Middleware
**Urdu**: درمیانی سافٹ ویئر / واسطہ  
**Explanation**: درخواست سے پہلے اور جواب کے بعد کام کرنے والا کوڈ۔ مثلاً کسی کی تصدیق دیکھنا۔

### Route
**Urdu**: راستہ / سرے کا رسته  
**Explanation**: API میں ایک رسته جو مخصوص کام کرتا ہے۔ مثلاً `/users` سے صارفین کی فہرست ملتی ہے۔

---

## 🤖 GENAI & MACHINE LEARNING

### LLM (Large Language Model)
**Urdu**: بڑا زبان ماڈل / بڑا لسانی نمونہ  
**Explanation**: ایک AI جو لاکھوں الفاظ سے سیکھا ہوا ہے۔ یہ سوالات کے جوابات دے سکتا ہے۔ مثلاً GPT-4 یا Claude۔

### Embedding
**Urdu**: سمندھ / ریاضیاتی نمائندگی  
**Explanation**: الفاظ یا متن کو نمبروں میں تبدیل کرنا۔ اس سے کمپیوٹر معنی سمجھ سکتا ہے۔

### Vector
**Urdu**: سمتیہ / رقم ریاضیاتی  
**Explanation**: نمبروں کا ایک گروپ۔ مثلاً (0.2, 0.5, 0.8) ایک vector ہے۔

### RAG (Retrieval Augmented Generation)
**Urdu**: حاصل کے ساتھ تیار کرنا / معلومات سے لکھنا  
**Explanation**: AI کو پہلے مناسب معلومات دیں، پھر اس سے جواب لکھوائیں۔ اس سے جھوٹ کم ہوتے ہیں۔

### Hallucination
**Urdu**: فریب / بنایا ہوا جواب  
**Explanation**: جب AI کوئی بات غلط بناتا ہے لیکن اعتماد سے کہتا ہے۔ RAG سے یہ مسئلہ کم ہوتا ہے۔

### Prompt
**Urdu**: اشارہ / ہدایت  
**Explanation**: وہ سوال یا ہدایت جو آپ AI کو دیتے ہیں۔

### Model
**Urdu**: ماڈل / نمونہ  
**Explanation**: ایک ریاضیاتی نظام جو سے سیکھا جاتا ہے۔ مثلاً GPT-4 ایک model ہے۔

### Training
**Urdu**: تربیت / سیکھنا  
**Explanation**: ڈیٹا دے کر AI کو سیکھنا۔ بہت لمبا عمل ہے (ہفتوں، مہینوں)۔

### Fine-tuning
**Urdu**: مزید بہتری / نکھار  
**Explanation**: پہلے سے بنے AI کو اپنی ضروریات سے مطابقت دینا۔

### Inference
**Urdu**: نتیجہ نکالنا / استعمال کرنا  
**Explanation**: جب سے سیکھا ہوا model استعمال کرتے ہیں۔ مثلاً AI سے سوال پوچھنا۔

### Vector Database
**Urdu**: سمتیہ ڈیٹا بیس / vector مخزن  
**Explanation**: ایک خاص ڈیٹا بیس جو embeddings کو تیز رفتاری سے تلاش کر سکتا ہے۔

### Semantic Search
**Urdu**: معنی پر مبنی تلاش / مطلب کی تلاش  
**Explanation**: الفاظ کی بجائے معنی سے تلاش کرنا۔ مثلاً "خوشخبری" تلاش کرنے سے "اچھی خبر" بھی آتی ہے۔

### LangChain
**Urdu**: زبان کی چین / نتائج کی زنجیر  
**Explanation**: ایک فریم ورک جو AI کو قابو میں رکھتا ہے اور مختلف کام کرتا ہے۔

### Prompt Engineering
**Urdu**: اشارے کی ترتیب / سوال کا بہتری  
**Explanation**: سوالات کو اس طریقے سے پوچھنا کہ AI بہتر جوابات دے۔

---

## 💾 DATABASE & STORAGE

### Database
**Urdu**: ڈیٹا بیس / معلومات مخزن  
**Explanation**: ایک منظم مخزن جہاں معلومات محفوظ رہتی ہے۔

### Query
**Urdu**: سوال / تلاش  
**Explanation**: ڈیٹا بیس سے معلومات مانگنا۔

### Schema
**Urdu**: نقشہ / ڈھانچہ  
**Explanation**: ڈیٹا بیس کا نقشہ - کیا معلومات ہے اور کیسی ہے۔

### Index
**Urdu**: انڈیکس / اشاریہ  
**Explanation**: تیز رفتاری سے تلاش کے لیے ایک خاص ترتیب۔

### Transaction
**Urdu**: لین دین / ایک متحرک سلسلہ  
**Explanation**: ڈیٹا بیس میں ایک یا زیادہ تبدیلیاں جو ایک ساتھ ہونی چاہیں۔

### ORM (Object Relational Mapping)
**Urdu**: چیز تعلق نقشہ / ڈیٹا بیس پل  
**Explanation**: ایک طریقہ جو پائتھن کے چیزوں کو ڈیٹا بیس سے جوڑتا ہے۔

### SQL
**Urdu**: ساختی تحقیق زبان / سوالات کی زبان  
**Explanation**: ڈیٹا بیس سے بات کرنے کی زبان۔

### PostgreSQL
**Urdu**: پوسٹ گریس ایس کیو ایل / ایک قسم کا ڈیٹا بیس  
**Explanation**: ایک شکتور ڈیٹا بیس جو بڑے پروگراموں میں استعمال ہوتا ہے۔

---

## 🌐 DEPLOYMENT & INFRASTRUCTURE

### Docker
**Urdu**: ڈاکر / ڈبے میں پروگرام  
**Explanation**: ایک طریقہ جو پروگرام اور اس کی ضروریات کو ایک ڈبے میں بند کر دیتا ہے۔ تمام جگہوں پر یکساں چلتا ہے۔

### Container
**Urdu**: کنٹینر / ڈبہ  
**Explanation**: ایک الگتھلگ ماحول جہاں پروگرام چلتا ہے۔

### Deployment
**Urdu**: تعینات / کام میں لگانا  
**Explanation**: اپنا پروگرام سرور پر ڈالنا تاکہ دوسرے اسے استعمال کر سکیں۔

### Scalability
**Urdu**: سائز میں بڑھاپن / بڑھتی صلاحیت  
**Explanation**: جب بہت زیادہ لوگ پروگرام استعمال کریں تو وہ سنبھل سکے۔

### Load Balancing
**Urdu**: بوجھ توازن / کام بانٹنا  
**Explanation**: کام کو مختلف سرورز میں بانٹنا تاکہ کوئی سرور بہت تھک نہ جائے۔

### Azure
**Urdu**: ازور / مائیکروسافٹ کا کلاؤڈ  
**Explanation**: انٹرنیٹ پر سرور کرایہ پر دینے والی کمپنی۔

### Cloud
**Urdu**: کلاؤڈ / انٹرنیٹ کے سرور  
**Explanation**: انٹرنیٹ پر ڈیٹا اور پروگرام رکھنا بجائے اپنے کمپیوٹر کے۔

### CI/CD
**Urdu**: مسلسل انضمام / خودکار تعینات  
**Explanation**: خودکار طریقہ جو کوڈ کو جانچتا ہے اور سرور پر ڈالتا ہے۔

---

## 🏗️ SYSTEM DESIGN

### Architecture
**Urdu**: تعمیر / ڈھانچہ  
**Explanation**: پروگرام کو کیسے بنایا جائے - کون سے حصے، کہاں جڑتے ہیں۔

### Scalable
**Urdu**: قابل توسیع / بڑھایا جا سکنے والا  
**Explanation**: پروگرام جو بہت زیادہ صارفین کو سنبھال سکے۔

### Microservices
**Urdu**: چھوٹی خدمتیں / کاموں میں تقسیم  
**Explanation**: بڑے پروگرام کو چھوٹے حصوں میں تقسیم کرنا۔

### Cache
**Urdu**: ذخیرہ / تیز حافظہ  
**Explanation**: اکثر استعمال ہونے والی معلومات کو تیز رفتاری سے دوبارہ دینا۔

### Queue
**Urdu**: لائن / ترتیب سے کام  
**Explanation**: کام کو لائن میں رکھنا اور ترتیب سے کرنا۔

### Rate Limiting
**Urdu**: رفتار محدود / تعداد کی حد  
**Explanation**: ایک وقت میں کتنے سوالات قبول کریں۔

### Load
**Urdu**: بوجھ / تعداد  
**Explanation**: ایک وقت میں کتنے صارفین پروگرام استعمال کر رہے ہیں۔

### Latency
**Urdu**: دیری / سست ہونا  
**Explanation**: سوال سے جواب تک کتنا وقت لگتا ہے۔

### Throughput
**Urdu**: کارکردگی / کام کی رفتار  
**Explanation**: ایک سیکنڈ میں کتنے سوالات جواب دیے جا سکتے ہیں۔

---

## 🔐 SECURITY

### Authentication
**Urdu**: شناخت / کون ہو تم  
**Explanation**: یقینی بنانا کہ صارف وہی ہے جو کہتا ہے کہ ہے۔

### Authorization
**Urdu**: اختیار / کیا کر سکتے ہو  
**Explanation**: شناخت کے بعد یقینی بنانا کہ صارف وہ کام کر سکتا ہے۔

### JWT (JSON Web Token)
**Urdu**: ٹوکن / داخلہ پرچی  
**Explanation**: ایک خفیہ پرچی جو صارف کی پہچان رکھتی ہے۔

### OAuth
**Urdu**: اوائتھ / اختیار دینا  
**Explanation**: دوسری سروس سے اجازت لیکر لاگ ان کرنا (جیسے Google سے)۔

### Encryption
**Urdu**: خفیہ کرنا / اندھیرہ میں ڈالنا  
**Explanation**: معلومات کو ایسے کوڈ میں ڈالنا کہ صرف اہل لوگ پڑھ سکیں۔

### Hash
**Urdu**: ہیش / ایک طرفہ ریاضی  
**Explanation**: معلومات کو ایسی شکل میں تبدیل کرنا جو واپس نہیں کی جا سکتی۔

---

## 📊 MONITORING & ANALYTICS

### Metrics
**Urdu**: اندازے / سنگار  
**Explanation**: پروگرام کی کارکردگی کو ناپنے کے طریقے۔ مثلاً رفتار، غلطیاں۔

### Logging
**Urdu**: ریکارڈ رکھنا / ڈائری لکھنا  
**Explanation**: پروگرام کی تمام تبدیلیوں کو لکھنا تاکہ بعد میں دیکھ سکیں۔

### Monitoring
**Urdu**: نگرانی / دیکھ بھال  
**Explanation**: مسلسل پروگرام کی حالت چیک کرنا۔

### Alert
**Urdu**: خبردار کرنا / انتباہ  
**Explanation**: جب کوئی مسئلہ ہو تو فوری بتانا۔

---

## 💬 CONSULTING & BUSINESS

### Stakeholder
**Urdu**: مفادات کا مالک / نمائندے  
**Explanation**: وہ لوگ جو پروگرام سے متاثر ہیں یا اہم ہیں۔

### ROI (Return on Investment)
**Urdu**: منافع / واپسی  
**Explanation**: کتنا منافع ملا اگر کتنا خرچ کیا۔

### MVP (Minimum Viable Product)
**Urdu**: سب سے کم ضروری پروگرام / چھوٹی شروعات  
**Explanation**: سب سے آسان ورژن بناؤ، پھر بہتری کرو۔

### Trade-off
**Urdu**: سمجھوتہ / ایک کا نقصان، دوسری کا فائدہ  
**Explanation**: اگر یہ فائدہ مند ہے تو وہ نقصان دہ ہو سکتا ہے۔

### Compliance
**Urdu**: پاسداری / ہدایات کی پیروی  
**Explanation**: قانون اور اصول کی پیروی کرنا۔

### Risk Management
**Urdu**: خطرہ سنبھالنا / مسائل سے بچاؤ  
**Explanation**: آنے والے مسائل کا اندازہ لگا کر ان سے بچنا۔

---

## 🎓 LEARNING & DEVELOPMENT

### Deep Learning
**Urdu**: گہری سیکھ / تہہ تک سمجھ  
**Explanation**: کوئی چیز سب سے ابتدائی سے گہرائی تک سیکھنا۔

### Framework
**Urdu**: ڈھانچہ / بنیادی ڈھانچہ  
**Explanation**: ایک تیار شدہ نظام جو پروگرام لکھنا آسان بناتا ہے۔

### Library
**Urdu**: لائبریری / کتابوں کا مجموعہ  
**Explanation**: پہلے سے لکھا ہوا کوڈ جو دوبارہ استعمال ہو سکتے ہیں۔

### Testing
**Urdu**: جانچ / آزمائش  
**Explanation**: پروگرام کو چیک کرنا کہ ٹھیک سے کام کرتا ہے۔

### Debugging
**Urdu**: خرابی ڈھونڈنا / غلطی تلاش  
**Explanation**: پروگرام میں غلطی تلاش کر کے ٹھیک کرنا۔

### Optimization
**Urdu**: بہتری / بہترین بنانا  
**Explanation**: پروگرام کو تیز یا کم میموری استعمال کرنے والا بنانا۔

---

## 🔗 COMMON ACRONYMS

| Acronym | English | Urdu | Meaning |
|---------|---------|------|---------|
| API | Application Programming Interface | ایپلیکیشن انٹرفیس | رابطہ |
| REST | Representational State Transfer | نمائندگی منتقلی | API بنانے کا طریقہ |
| HTTP | Hypertext Transfer Protocol | ہائپر ٹیکسٹ منتقل | انٹرنیٹ کی زبان |
| SQL | Structured Query Language | ڈیٹا کی زبان | ڈیٹا بیس سے بات کرنا |
| JSON | JavaScript Object Notation | جے سن | معلومات کا فارمیٹ |
| XML | Extensible Markup Language | ایکس ایم ایل | معلومات کا فارمیٹ |
| DB | Database | ڈیٹا بیس | معلومات مخزن |
| CPU | Central Processing Unit | مرکزی پروسیسر | دماغ |
| RAM | Random Access Memory | تیز حافظہ | فوری حافظہ |
| GPU | Graphics Processing Unit | گرافکس پروسیسر | تصویری کمپیوٹ |
| SSH | Secure Shell | محفوظ شیل | سرور سے محفوظ بات |
| VPN | Virtual Private Network | نجی نیٹ ورک | انجمن سے محفوظ رابطہ |

---

## 📖 Quick Reference Table

| Category | Key Terms |
|----------|-----------|
| **Python** | Bytecode, VM, GIL, Thread, Async, Event Loop |
| **Backend** | API, REST, Endpoint, HTTP Methods, Status Code |
| **GenAI** | LLM, Embedding, Vector, RAG, Hallucination, Prompt |
| **Database** | Query, Schema, Index, Transaction, ORM, SQL |
| **DevOps** | Docker, Container, Deployment, Scalability, Cloud |
| **Design** | Architecture, Microservices, Cache, Queue, Latency |
| **Security** | Authentication, Authorization, JWT, OAuth, Encryption |
| **Business** | Stakeholder, ROI, MVP, Trade-off, Compliance |

---

## 🎯 How to Use This Glossary in Your Studies

1. **While Reading**: جب کوئی مشکل لفظ آئے تو یہاں سے معنی لیں
2. **Before Interview**: اہم اصطلاحات کا اردو معنی یاد رکھیں
3. **During Interview**: اگر لفظ بھول جائیں تو دوسری طریقے سے سمجھائیں
4. **Practice**: اردو میں ہر concept کی وضاحت کریں

---

## 💡 Pro Tips for Non-Native Speakers

✅ **سیکھ کی ترتیب**:
1. انگریزی میں سمجھو
2. اردو میں سوچو
3. سادہ انگریزی میں کہو

✅ **مشکل الفاظ کے لیے**:
- اگر exact ترجمہ نہیں ہے تو concept سمجھاؤ
- مثال دیں
- متعلقہ الفاظ استعمال کریں

✅ **انٹرویو میں**:
- سادہ الفاظ استعمال کریں
- مثالیں دیں
- اگر لفظ غلط ہو تو concept صحیح ہونا اہم ہے

---

**یہ glossary ہمیشہ update ہوگی۔ جب نیا لفظ سیکھو تو یہاں add کرو۔**

**Good luck with your preparation! بہترین کامیابی کی دعائیں!**
