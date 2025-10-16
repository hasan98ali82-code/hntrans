<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HNTrans - ترجمة با丁ية إلى عربية</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        textarea {
            width: 90%;
            max-width: 500px;
            height: 100px;
            font-size: 16px;
            padding: 10px;
            border: 2px solid #ccc;
            border-radius: 8px;
            resize: none;
            display: block;
            margin: 20px auto;
        }
        button {
            font-size: 16px;
            padding: 10px 20px;
            margin: 5px;
            border: none;
            border-radius: 6px;
            background-color: #4CAF50;
            color: white;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
        #translation {
            font-size: 20px;
            color: #333;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <h1>HNTrans - ترجمة با丁ية إلى عربية</h1>
    <textarea id="inputText" placeholder="أدخل النص هنا..."></textarea>
    <button onclick="translateText()">ترجم</button>
    <div id="translation"></div>

    <script>
        const dictionary = [
            { badini: "چاوانی", arabic: "مرحبا" },
            { badini: "چ دکەی", arabic: "ماذا تفعل" },
            { badini: "چ هەیە", arabic: "ماذا يوجد" },
            { badini: "چ نینە", arabic: "ماذا لا يوجد" },
            { badini: "ب چەندێ یە", arabic: "كم ثمنه" },
            { badini: "تشت", arabic: "شيء" },
            { badini: "نیشا تە بدەم", arabic: "أريك" },
            { badini: "جان", arabic: "حلو" },
            { badini: "کرێت", arabic: "بشع" },
            { badini: "چاڤ", arabic: "عيون" },
            { badini: "چاڤ", arabic: "عين" },
            { badini: "گری", arabic: "بكاء" },
            { badini: "کەنی", arabic: "ضحك" },
            { badini: "ماموستا", arabic: "أستاذ" },
            { badini: "دکتور", arabic: "دكتور" },
            { badini: "پەرستار", arabic: "ممرض" },
            { badini: "هاریکارێ دكتور", arabic: "مساعد طبيب" },
            { badini: "دکتور نوژدار", arabic: "طبيب مختص" },
            { badini: "زەلام", arabic: "رجال" },
            { badini: "ئافرەت", arabic: "woman" },
            { badini: "هونەر", arabic: "فن" },
            { badini: "دەرگەھ", arabic: "باب" },
            { badini: "دەیک", arabic: "أم" },
            { badini: "باب", arabic: "أب" },
            { badini: "چەکوچ", arabic: "مطرقة" },
            { badini: "مەڕ", arabic: "كرك" },
            { badini: "خەلەک", arabic: "حلقة" },
            { badini: "قوریک", arabic: "قوري" },
            { badini: "رێڤەبەر", arabic: "مدير" },
            { badini: "نڤێسەر", arabic: "كاتب" },
            { badini: "پارێزەر", arabic: "محامي" },
            { badini: "دادوەر", arabic: "قاضي" },
            { badini: "شوفێر", arabic: "سائق" },
            { badini: "نڤینک", arabic: "دوشك" },
            { badini: "توڕە", arabic: "عصبي" },
            { badini: "نیسک", arabic: "عدس" },
            { badini: "نوک", arabic: "حمص" },
            { badini: "فاسولی", arabic: "فاصولية" },
            { badini: "باقلک", arabic: "باقلة" },
            { badini: "دەستنڤێژا زراڤ", arabic: "تبول" },
            { badini: "دەستنڤێژا ستیر", arabic: "تخري" },
            { badini: "مەنزەرە", arabic: "منظرة" },
            { badini: "تاری", arabic: "عتمة" },
            { badini: "تاریبوون", arabic: "ظلام" },
            { badini: "خەریبی", arabic: "اشتياق" },
            { badini: "هەمبێز", arabic: "ضمة، عناق" },
            { badini: "گەلەک", arabic: "كثير" },
            { badini: "پیچەک", arabic: "قليل" },
            { badini: "قوسک", arabic: "مزهريّة" },
            { badini: "پەردە", arabic: "برْدة" },
            { badini: "سەلاجە", arabic: "ثلاجة" },
            { badini: "بەراد", arabic: "براد" },
            { badini: "گول", arabic: "ورد" },
            { badini: "لەیموندز", arabic: "ليمون" },
            { badini: "گڵۆب", arabic: "جِلُوب" },
            { badini: "سوندە", arabic: "صوندة" },
            { badini: "تلەفزیون", arabic: "تلفزيون" },
            { badini: "بەنیشت", arabic: "علكة" },
            { badini: "ماچ", arabic: "بوسة" },
            { badini: "هنگڤین", arabic: "عسل" },
            { badini: "ماست", arabic: "لبن" },
            { badini: "پەنیر", arabic: "جبن" },
            { badini: "هێک", arabic: "بيض" },
            { badini: "لیفک", arabic: "لیفة" },
            { badini: "گەنموک", arabic: "ذرة" },
            { badini: "فروشت", arabic: "باع" },
            { badini: "کری", arabic: "اشترى" },
            { badini: "کرێ", arabic: "إيجار" },
            { badini: "لەق", arabic: "عضة" },
            { badini: "پارە", arabic: "مال، فلوس" },
            { badini: "لێبورین", arabic: "سماح" },
            { badini: "بوری", arabic: "مضى، مرور" },
            { badini: "هاتە", arabic: "أصبح" },
            { badini: "ئازادی", arabic: "حرية" },
            { badini: "ئاشتی", arabic: "سلام" },
            { badini: "چ حالە", arabic: "كيف الحال" },
            { badini: "ئەرێ تویێ باشی", arabic: "هل أنت بخير؟" },
            { badini: "ئاهەنگ
