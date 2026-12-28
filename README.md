\# AI Lab | Local CPU AI Environment



\## معمل الذكاء الاصطناعي المحلي



دليل إعداد بيئة ذكاء اصطناعي محلية على Windows، باستخدام:



\- Python 3.11.9

\- PyTorch CPU

\- llama-cpp-python

\- llama.cpp

\- GGUF Models

\- CMake

\- Microsoft Visual C++ Build Tools



الهدف من المشروع هو تجهيز بيئة مستقرة لتشغيل نماذج الذكاء الاصطناعي محليًا على المعالج CPU، مع إمكانية بناء مكتبة llama-cpp-python وتوزيعها بصيغة Wheel.



\---



\# 1. مواصفات الجهاز المستخدم



| المكوّن | المواصفات |

|---|---|

| Operating System | Windows 64-bit |

| Processor | Intel Core i5-5300U |

| RAM | 16 GB |

| Graphics | Intel HD Graphics 5500 |

| Python | 3.11.9 |

| PyTorch | 2.16.0+cpu |

| llama-cpp-python | 0.3.38 |

| Backend | CPU |



هذه المواصفات هي آخر مواصفات أبلغ عنها صاحب المشروع.



\---



\# 2. إنشاء بيئة Python



أولًا، ثبّت Python 3.11.9 بنسخة 64-bit.



الرابط الرسمي:



https://www.python.org/downloads/release/python-3119/



افتح CMD:



```cmd

mkdir C:\\Users\\oskam\\Desktop\\AI-projects

```



انتقل إلى المجلد:



```cmd

cd /d C:\\Users\\oskam\\Desktop\\AI-projects

```



أنشئ البيئة الافتراضية:



```cmd

py -3.11 -m venv .env

```



فعّل البيئة:



```cmd

.env\\Scripts\\activate

```



حدّث أدوات Python:



```cmd

python -m pip install --upgrade pip setuptools wheel

```



تحقق من الإصدار:



```cmd

python --version

```



النتيجة:



```text

Python 3.11.9

```



\*\*ملاحظة:\*\* إذا كانت `.env` موجودة بالفعل، لا تعِد إنشاءها. فعّلها فقط.



\---



\# 3. تثبيت PyTorch CPU



نفّذ:



```cmd

python -m pip install torch --index-url https://download.pytorch.org/whl/cpu

```



اختبر المكتبة:



```cmd

python -c "import torch; print('Torch:', torch.\_\_version\_\_); print(torch.rand(2,2))"

```



النتيجة الفعلية التي ظهرت أثناء تجهيز البيئة:



```text

Torch: 2.16.0+cpu



tensor(\[\[0.0911, 0.2502],

&#x20;       \[0.7659, 0.9675]])

```



هذا يؤكد نجاح استيراد PyTorch وتنفيذ عملية حسابية على Tensor.



\---



\# 4. حل مشكلة Microsoft Visual C++ DLL



أثناء الاختبار الأول ظهرت الرسالة:



```text

Microsoft Visual C++ Redistributable is not installed



ImportError: DLL load failed while importing \_C

```



المشكلة كانت مرتبطة بتحميل مكتبات DLL المطلوبة لتشغيل PyTorch.



\## الحل



تحميل Microsoft Visual C++ Redistributable x64:



https://aka.ms/vc14/vc\_redist.x64.exe



تثبيت الحزمة، ثم إعادة تشغيل Windows.



بعد ذلك نجح اختبار PyTorch.



\---



\# 5. تثبيت llama-cpp-python



الإصدار المستخدم:



```text

llama-cpp-python 0.3.38

```



للتثبيت باستخدام حزمة CPU جاهزة:



```cmd

python -m pip install llama-cpp-python==0.3.38 --extra-index-url https://abetlen.github.io/llama-cpp-python/whl/cpu

```



اختبار الاستيراد:



```cmd

python -c "import llama\_cpp; print('Llama CPP OK')"

```



نجح استيراد المكتبة.



لكن عند اختبار المحرك ظهرت مشكلة أخرى.



\---



\# 6. مشكلة Illegal Instruction



أمر الاختبار:



```cmd

python -c "from llama\_cpp import llama\_cpp; print(llama\_cpp.llama\_print\_system\_info().decode())"

```



أظهر:



```text

OSError: \[WinError -1073741795]



Windows Error 0xc000001d

```



الرمز:



```text

STATUS\_ILLEGAL\_INSTRUCTION

```



يشير إلى محاولة تنفيذ تعليمة غير صالحة أو غير مدعومة.



كان أحد الاحتمالات أن النسخة الثنائية من llama.cpp تستخدم تعليمات CPU غير مناسبة للمعالج.



لذلك تقرر إعادة بناء المكتبة من المصدر باستخدام إعدادات CPU محافظة.



\---



\# 7. تثبيت أدوات البناء



\## CMake وNinja



داخل بيئة Python:



```cmd

python -m pip install cmake ninja

```



التحقق:



```cmd

cmake --version

```



```cmd

ninja --version

```



\## Microsoft Visual Studio Build Tools



الصفحة الرسمية:



https://visualstudio.microsoft.com/visual-cpp-build-tools/



أثناء التثبيت، اختر:



```text

Desktop development with C++

```



وتأكد من وجود:



\- MSVC C++ Build Tools

\- Windows SDK

\- C++ CMake Tools



بعد التثبيت افتح:



```text

x64 Native Tools Command Prompt for VS

```



واختبر المترجم:



```cmd

cl

```



يجب أن تظهر معلومات إصدار Microsoft C/C++ Compiler.



\---



\# 8. حل مشكلة Windows Long Paths



أثناء محاولة بناء llama-cpp-python من المصدر، ظهر الخطأ:



```text

ERROR: Could not install packages due to an OSError:



\[Errno 2] No such file or directory

```



وكان المسار طويلًا جدًا داخل:



```text

vendor\\llama.cpp\\ui\\apps\\chat\\src\\lib\\components\\

```



كما ظهر تحذير:



```text

Windows Long Path support is not enabled

```



\## الحل الأول: تفعيل Long Paths



افتح CMD كمسؤول:



```cmd

reg add "HKLM\\SYSTEM\\CurrentControlSet\\Control\\FileSystem" /v LongPathsEnabled /t REG\_DWORD /d 1 /f

```



تحقق:



```cmd

reg query "HKLM\\SYSTEM\\CurrentControlSet\\Control\\FileSystem" /v LongPathsEnabled

```



القيمة المطلوبة:



```text

LongPathsEnabled    REG\_DWORD    0x1

```



أعد تشغيل Windows.



\## الحل الثاني: تقصير مسار TEMP



```cmd

if not exist C:\\tmp mkdir C:\\tmp

```



```cmd

set TEMP=C:\\tmp

```



```cmd

set TMP=C:\\tmp

```



هذه المتغيرات تنطبق على جلسة CMD الحالية.



\---



\# 9. بناء llama-cpp-python من المصدر



افتح:



```text

x64 Native Tools Command Prompt for VS

```



ثم:



```cmd

cd /d C:\\Users\\oskam\\Desktop\\AI-projects

```



فعّل البيئة:



```cmd

.env\\Scripts\\activate

```



احفظ قائمة المكتبات قبل التعديل:



```cmd

python -m pip freeze > requirements-before-build.txt

```



اضبط إعدادات البناء:



```cmd

set CMAKE\_ARGS=-DGGML\_NATIVE=OFF -DGGML\_AVX=ON -DGGML\_AVX2=OFF -DGGML\_FMA=OFF -DGGML\_F16C=OFF

```



\## شرح إعدادات CPU



| الإعداد | القيمة | الغرض |

|---|---|---|

| GGML\_NATIVE | OFF | عدم تحسين البناء حصريًا للمعالج الحالي |

| GGML\_AVX | ON | تفعيل AVX |

| GGML\_AVX2 | OFF | تعطيل AVX2 |

| GGML\_FMA | OFF | تعطيل FMA |

| GGML\_F16C | OFF | تعطيل F16C |



هذه إعدادات محافظة بهدف تحسين التوافق، وليست بالضرورة الأسرع.



\## تنفيذ البناء



```cmd

python -m pip install --no-cache-dir --no-binary=llama-cpp-python llama-cpp-python==0.3.38

```



هذا الأمر يطلب بناء المكتبة من المصدر بدل استخدام Wheel جاهزة.



\---



\# 10. اختبار المحرك بعد البناء



نفّذ:



```cmd

python -c "from llama\_cpp import llama\_cpp; print(llama\_cpp.llama\_print\_system\_info().decode())"

```



النتيجة التي ظهرت بالفعل:



```text

CPU : SSE3 = 1 | SSSE3 = 1 | AVX = 1 | BMI2 = 1 | LLAMAFILE = 1 | OPENMP = 1 | REPACK = 1 |

```



وهذا يؤكد نجاح استدعاء المحرك وطباعة معلوماته.



لكن لا يزال اختبار تحميل نموذج GGUF وتوليد استجابة مطلوبًا للتأكد من عمل الاستدلال بالكامل.



\---



\# 11. إنشاء Wheel



بعد نجاح بناء المكتبة، يمكن إنشاء ملف Wheel للاحتفاظ به وإعادة تثبيته.



افتح x64 Native Tools Command Prompt.



انتقل إلى المشروع:



```cmd

cd /d C:\\Users\\oskam\\Desktop\\AI-projects

```



فعّل البيئة:



```cmd

.env\\Scripts\\activate

```



أنشئ مجلد Wheels:



```cmd

if not exist wheels mkdir wheels

```



اضبط المسار المؤقت:



```cmd

if not exist C:\\tmp mkdir C:\\tmp

set TEMP=C:\\tmp

set TMP=C:\\tmp

```



اضبط إعدادات CPU:



```cmd

set CMAKE\_ARGS=-DGGML\_NATIVE=OFF -DGGML\_AVX=ON -DGGML\_AVX2=OFF -DGGML\_FMA=OFF -DGGML\_F16C=OFF

```



نفّذ:



```cmd

python -m pip wheel --no-cache-dir --no-deps --no-binary=llama-cpp-python --wheel-dir wheels llama-cpp-python==0.3.38

```



\*\*مهم:\*\* هذا الأمر يعيد بناء المكتبة من المصدر. لا يستخرج ملف Wheel من النسخة المثبتة تلقائيًا.



بعد اكتمال البناء:



```cmd

dir wheels\\\*.whl

```



اسم الملف المتوقع:



```t\*xt

llama\_cpp\_python-0.3.38-cp311-c\*311-win\_amd64.whl

```



قد يختلف ال\*سم الفعلي، لذلك يجب التحقق منه.



\-\*-



\# 12. توافق Wheel مع الأجهزة ال\*خرى



ملف Wheel الذي يحمل الاسم:



`\*`text

llama\_cpp\_python-0.3.38-cp31\*-cp311-win\_amd64.whl

```



مخصص لـ:\*

\- CPython 3.11

\- Windows x64

\- مع\*لج متوافق مع تعليمات البناء المستخ\*مة



\## هل يعمل\*على Python 3.12؟



لا، ليس إذا\*كان يحمل وسم:



```text

cp311-cp311\*```



\## هل يعمل على معالج\*Intel مختلف؟



ممكن، بشرط\*دعم التعليمات المطلوبة.



\## هل يعم\* على AMD\*



ممكن أيضًا إذا تو\*رت التعليمات المطلوبة.



\*# هل يعمل على معالج لا يدعم AVX؟



\*لنسخة\*المبنية بإعداد:



\*``text

GGML\_AVX=ON

```



لي\*ت مناسبة للا\*تماد عليها مع معالج لا يدعم AVX.



\*# هل يعمل على Linux؟



لا، ملف Wind\*ws Wheel لا يعمل مباشرة على Linux.\*

\## هل يحتاج Visual C++ Redistribu\*able؟



قد يحتاج مكتبات تشغيل Visua\* C++ المناسبة على الجهاز الهدف.



\-\*-



\# 13. اختبار Wheel\*قبل النشر



أنشئ بيئة\*اختبار مستقلة:



```cmd

cd /d C:\\Us\*rs\\oskam\\Desktop\\AI-projects

```



\*``cmd

py -3.11 -m venv wheel\_test

\*``



ثم:



```cmd

wheel\_test\\Scripts\*python -m pip install --upgrade pi\*

```



ثبّت Wheel:



```cmd

wheel\_te\*t\\Scripts\\python -m pip install wh\*els\\llama\_cpp\_python-0.3.38-cp311-\*p311-win\_amd64.whl

```



استبدل اسم\*الملف بالاسم الحقيقي إن اختلف.



اخ\*بر المحرك:



```cmd

wheel\_test\\Scri\*ts\\python -c "from llama\_cpp impor\* llama\_cpp; print(llama\_cpp.llama\_\*rint\_system\_info().decode())"

```

\*إذا نجح، أصبحت Wheel جاهزة للاختبا\* على جهاز آخر متوافق.



\---



\# 14. \*جهيز مستودع GitHub



اسم المستودع ا\*مقترح:



```text

llama-cpp-python-c\*u-build

```



هيكل المستودع:



```te\*t

llama-cpp-python-cpu-build/

|

|-\* README.md

|-- .gitignore

|-- buil\*/

|   |-- build-windows-cpu.cmd

|

\*-- docs/

|   |-- troubleshooting.m\*

|

|-- requirements/

|   |-- requi\*ements-working.txt

```



ملف Wheel \*ُفضّل نشره داخل GitHub Releases بد\* إضافته إلى ملفات Git العادية.



\##\*إعداد Git



```cmd

git config --glo\*al user.name "Osama"

```



استخدم ب\*يدك الحقيقي المرتبط بـGitHub أو بر\*د noreply الخاص بحسابك:



```cmd

gi\* config --global user.email "YOUR\_\*MAIL@example.com"

```



استبدل البر\*د التجريبي.



\## تسجيل الدخول



```c\*d

gh auth login

```



ثم:



```cmd

g\* auth status

```



\## إنشاء المستود\*



افتح CMD داخل المجلد الذي يحتوي \*لى README.md:



```cmd

git init

```\*

```cmd

git add README.md

```



```\*md

git commit -m "Add AI Lab docum\*ntation"

```



ثم لإنشاء مستودع جدي\*:



```cmd

gh repo create llama-cpp\*python-cpu-build --public --source\*. --remote origin --push

```



إذا \*ان المستودع موجودًا بالفعل، لا تنش\*ه مرة ثانية.



استخدم المستودع المو\*ود واربطه بالمجلد المحلي.



\---



\# \*5. نشر Wheel على GitHub Releases



\*عد إنشاء المستودع ونجاح بناء Wheel\*



1\. افتح المستودع على GitHub.

2\. \*ختر Releases.

3\. اختر Draft a new \*elease.

4\. أنشئ Tag باسم:



```text\*v0.3.38-cpu-win-cp311

```



5\. اكتب\*عنوان الإصدار:



```text

llama-cpp-\*ython 0.3.38 CPU Windows CPython 3\*11

```



6\. ارفع ملف Wheel.

7\. اكتب\*وصف إعدادات البناء.



مثال:



```tex\*

Unofficial community CPU build.



\*ython: CPython 3.11

Platform: Wind\*ws x64

llama-cpp-python: 0.3.38



B\*ild configuration:

GGML\_NATIVE=OFF\*GGML\_AVX=ON

GGML\_AVX2=OFF

GGML\_FMA\*OFF

GGML\_F16C=OFF



This is not an \*fficial upstream release.

```



بعد\*ا انشر Release.



\---



\# 16. اختبار\*نموذج GGUF فعلي



بعد تنزيل نموذج G\*UF صغير ومتوافق، ضع الملف مثلًا دا\*ل:



```text

C:\\models\\

```



نفّذ ا\*أمر التالي بعد استبدال `model.gguf\* باسم ملفك الحقيقي:



```cmd

python\*-c "from llama\_cpp import Llama; m\*Llama(model\_path=r'C:\\models\\model\*gguf', n\_ctx=1024, n\_threads=4, n\_\*pu\_layers=0); print(m('Hello', max\*tokens=32)\['choices']\[0]\['text'])"\*```



نجاح هذا الاختبار يؤكد القدرة\*على تحميل النموذج وتوليد النص.



لم\*يتم تأكيد تنفيذ هذا الاختبار بعد أ\*ناء إعداد المعمل.



\---



\# 17. حفظ \*الة البيئة



بعد التأكد من نجاح الم\*تبات:



```cmd

python -m pip freeze\*> requirements-working.txt

```



اع\*ض معلومات Torch:



```cmd

python -m\*pip show torch

```



اعرض معلومات l\*ama-cpp-python:



```cmd

python -m \*ip show llama-cpp-python

```



احتف\* بهذه المعلومات مع إعدادات البناء \*ملف Wheel.



\---



\# 18. سجل المشاكل\*والحلول



| المشكلة | الحل |

|---|-\*-|

| PyTorch DLL Load Failed | تثب\*ت Visual C++ Redistributable |

| W\*ndows Error 0xc000001d | إعادة بنا\* llama.cpp بإعدادات CPU محافظة |

|\*CMake not recognized | تثبيت CMake\*|

| cl not recognized | تثبيت Buil\* Tools واستخدام Native Tools Promp\* |

| Windows Long Paths | تفعيل Lo\*gPathsEnabled |

| pip No such file\*or directory | تقصير TEMP وتفعيل L\*ng Paths |

| Wheel غير موجودة | تش\*يل pip wheel والتحقق من نجاح البنا\* |

| Git Author identity unknown |\*إعداد user.name وuser.email |

| Gi\*Hub CLI Authentication | تنفيذ gh \*uth login |

| README.md not found \* إنشاء الملف داخل مجلد المستودع |

\*---



\# 19. المصادر الرسمية



Python\*

https://www.python.org/



PyTorch:\*https://pytorch.org/get-started/lo\*ally/



llama-cpp-python:

https://g\*thub.com/abetlen/llama-cpp-python

\*Visual Studio Build Tools:

https:/\*visualstudio.microsoft.com/visual-\*pp-build-tools/



Microsoft Visual \*++ Redistributable:

https://learn.\*icrosoft.com/en-us/cpp/windows/lat\*st-supported-vc-redist



Windows Lo\*g Paths:

https://learn.microsoft.c\*m/en-us/windows/win32/fileio/maximum-file-path-limitation



GitHub CLI:

https://cli.github.com/



GitHub Releases:

https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository



\---



\# Project Status



| Component | Status |

|---|---|

| Python 3.11.9 | Working |

| PyTorch CPU 2.16.0 | Working |

| llama-cpp-python 0.3.38 | Backend information test passed |

| CPU Backend | Initialized successfully |

| GGUF Model Inference | Not tested yet |

| Wheel Build | Not confirmed yet |

| GitHub Release | Not confirmed yet |



\---



\## License and Attribution



This repository documents a locally built version of llama-cpp-python.



The original llama-cpp-python project is maintained separately.



This build is not an official release of the upstream project.



Before distributing binaries, review the applicable upstream licenses and include the required notices.



\---



\*\*Maintained by Osama\*\*



Local AI Lab | Windows CPU Environment

