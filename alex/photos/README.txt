ضع هنا الصور الحقيقية (jpg/webp) ثم اربطها في manifest.json، مثال:
{
  "cat:food": ["photos/food1.jpg","photos/food2.jpg","photos/food3.jpg"],
  "sub:مطاعم": ["photos/rest1.jpg"],
  "s12": ["photos/shop12-a.jpg","photos/shop12-b.jpg"]
}
المفتاح cat:<id القسم> لكل نشاط في القسم، وsub:<اسم القسم الفرعي>، أو s<رقم> لنشاط بعينه. الأولوية للنشاط ثم القسم الفرعي ثم القسم.
الصور من حسابات المحلات تُستخدم بموافقة أصحابها فقط.
