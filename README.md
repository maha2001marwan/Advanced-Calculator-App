# 📱 calc_app

آلة حاسبة متقدمة احترافية باستخدام Flutter  
Advanced Calculator App built with Flutter

---

## ✨ الوصف (Description)
تطبيق آلة حاسبة متكامل بواجهة حديثة، يدعم:
- العمليات الحسابية الأساسية والمتقدمة
- حفظ وعرض سجل العمليات (History)
- تخصيص الثيمات (Themes)
- استخدام مكتبة **math_expressions** لحل المعادلات الرياضية

---

## 🚀 طريقة التشغيل (Getting Started)
1. تأكد من تثبيت [Flutter](https://flutter.dev) على جهازك.
2. انسخ المستودع:
   ```bash
   git clone https://github.com/username/calc_app.git
ادخل إلى مجلد المشروع:

bash
cd calc_app
ثبّت الحزم:

bash
flutter pub get
شغّل التطبيق:

bash
flutter run
📂 هيكل المشروع (Project Structure)
main.dart → نقطة البداية للتطبيق

calculator_screen.dart → واجهة الآلة الحاسبة

calc_button.dart → تصميم الأزرار

calc_display.dart → شاشة العرض

history_screen.dart → شاشة السجل

calc_controller.dart → منطق التحكم بالعمليات

app_theme.dart → إدارة الثيمات والألوان

🛠️ الاعتمادات (Dependencies)
get لإدارة الحالة والتنقل

flutter_screenutil (pub.dev in Bing) لدعم الشاشات المختلفة

google_fonts (pub.dev in Bing) لاستخدام خطوط احترافية

shared_preferences (pub.dev in Bing) لحفظ البيانات محليًا

math_expressions (pub.dev in Bing) لحل المعادلات الرياضية