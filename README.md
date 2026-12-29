Last updated: 2026-12-01

# مكتبة phonenumbers للغة APL

أرقام الهواتف. كلمات عربية للغة APL تلف حزمة Python الحقيقية `phonenumbers`.

## التثبيت

```
عمار مكتبة تحميل phonenumbers
```

أو من داخل مشروعك:

```apl
استورد phonenumbers
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `phonenumbers`، فلازم تكون متسطبة:

```
pip install phonenumbers
```

## الكلمات اللي بتضيفها

**246 عنصراً عربياً** (الدوال: 118، الثوابت: 128).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ارقام_هواتف_اسياوتيبيفورماتير_اس_ياو_نوع_فورماتير` | `phonenumbers.asyoutypeformatter.AsYouTypeFormatter` | دالة |
| `ارقام_هواتف_اسياوتيبيفورماتير_اس_ياو_نوع_فورماتير_امسح` | `phonenumbers.asyoutypeformatter.AsYouTypeFormatter.clear` | دالة |
| `ارقام_هواتف_اسياوتيبيفورماتير_اس_ياو_نوع_فورماتير_جلب_ريميمبيريد_بوسيتيون` | `phonenumbers.asyoutypeformatter.AsYouTypeFormatter.get_remembered_position` | دالة |
| `ارقام_هواتف_اسياوتيبيفورماتير_اس_ياو_نوع_فورماتير_ينبوت_ديجيت` | `phonenumbers.asyoutypeformatter.AsYouTypeFormatter.input_digit` | دالة |
| `ارقام_هواتف_تيميزون_وقت_زونيس_فور_جيوجرافيكال_رقم` | `phonenumbers.timezone.time_zones_for_geographical_number` | دالة |
| `ارقام_هواتف_تيميزون_وقت_زونيس_فور_رقم` | `phonenumbers.timezone.time_zones_for_number` | دالة |
| `ارقام_هواتف_جيوكودير_ديسكريبتيون_فور_رقم` | `phonenumbers.geocoder.description_for_number` | دالة |
| `ارقام_هواتف_جيوكودير_ديسكريبتيون_فور_فاليد_رقم` | `phonenumbers.geocoder.description_for_valid_number` | دالة |
| `ارقام_هواتف_جيوكودير_كاونتري_اسم_فور_رقم` | `phonenumbers.geocoder.country_name_for_number` | دالة |
| `ارقام_هواتف_ري_وتيل_ري_كومبيل` | `phonenumbers.re_util.re_compile` | دالة |
| `ارقام_هواتف_ري_وتيل_فولماتش` | `phonenumbers.re_util.fullmatch` | دالة |
| `ارقام_هواتف_ري_وتيل_ينابل_باتيرن_ذاكرة_مؤقتة` | `phonenumbers.re_util.enable_pattern_cache` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_شورت_رقم_كوست` | `phonenumbers.shortnumberinfo.ShortNumberCost` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_كونيكتس_إلى_يميرجينسي_رقم` | `phonenumbers.shortnumberinfo.connects_to_emergency_number` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_بوسيبل_شورت_رقم` | `phonenumbers.shortnumberinfo.is_possible_short_number` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_بوسيبل_شورت_رقم_فور_ريجيون` | `phonenumbers.shortnumberinfo.is_possible_short_number_for_region` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_سمس_سيرفيك_فور_ريجيون` | `phonenumbers.shortnumberinfo.is_sms_service_for_region` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_فاليد_شورت_رقم` | `phonenumbers.shortnumberinfo.is_valid_short_number` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_فاليد_شورت_رقم_فور_ريجيون` | `phonenumbers.shortnumberinfo.is_valid_short_number_for_region` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_كارير_سبيسيفيك` | `phonenumbers.shortnumberinfo.is_carrier_specific` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_كارير_سبيسيفيك_فور_ريجيون` | `phonenumbers.shortnumberinfo.is_carrier_specific_for_region` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_هل_يميرجينسي_رقم` | `phonenumbers.shortnumberinfo.is_emergency_number` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_يكسبيكتيد_كوست` | `phonenumbers.shortnumberinfo.expected_cost` | دالة |
| `ارقام_هواتف_شورتنومبيرينفو_يكسبيكتيد_كوست_فور_ريجيون` | `phonenumbers.shortnumberinfo.expected_cost_for_region` | دالة |
| `ارقام_هواتف_فونيميتاداتا_رقم_فورمات` | `phonenumbers.phonemetadata.NumberFormat` | دالة |
| `ارقام_هواتف_فونيميتاداتا_رقم_فورمات_ميرج_فروم` | `phonenumbers.phonemetadata.NumberFormat.merge_from` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_رقم_ديسك` | `phonenumbers.phonemetadata.PhoneNumberDesc` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_رقم_ديسك_ميرج_فروم` | `phonenumbers.phonemetadata.PhoneNumberDesc.merge_from` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا` | `phonenumbers.phonemetadata.PhoneMetadata` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_حمّل_كل` | `phonenumbers.phonemetadata.PhoneMetadata.load_all` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_ريجيستير_ريجيون_لودير` | `phonenumbers.phonemetadata.PhoneMetadata.register_region_loader` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_ريجيستير_شورت_ريجيون_لودير` | `phonenumbers.phonemetadata.PhoneMetadata.register_short_region_loader` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_ريجيستير_نونجيو_ريجيون_لودير` | `phonenumbers.phonemetadata.PhoneMetadata.register_nongeo_region_loader` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_شورت_ميتاداتا_فور_ريجيون` | `phonenumbers.phonemetadata.PhoneMetadata.short_metadata_for_region` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_ميتاداتا_فور_ريجيون` | `phonenumbers.phonemetadata.PhoneMetadata.metadata_for_region` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_ميتاداتا_فور_ريجيون_ور_كالينج_كود` | `phonenumbers.phonemetadata.PhoneMetadata.metadata_for_region_or_calling_code` | دالة |
| `ارقام_هواتف_فونيميتاداتا_فون_ميتاداتا_ميتاداتا_فور_نونجيو_ريجيون` | `phonenumbers.phonemetadata.PhoneMetadata.metadata_for_nongeo_region` | دالة |
| `ارقام_هواتف_فونينومبير_فروزين_فون_رقم` | `phonenumbers.phonenumber.FrozenPhoneNumber` | دالة |
| `ارقام_هواتف_فونينومبير_فون_رقم` | `phonenumbers.phonenumber.PhoneNumber` | دالة |
| `ارقام_هواتف_فونينومبير_فون_رقم_امسح` | `phonenumbers.phonenumber.PhoneNumber.clear` | دالة |
| `ارقام_هواتف_فونينومبير_فون_رقم_ميرج_فروم` | `phonenumbers.phonenumber.PhoneNumber.merge_from` | دالة |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك` | `phonenumbers.phonenumber.CountryCodeSource` | دالة |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك_إلى_نص` | `phonenumbers.phonenumber.CountryCodeSource.to_string` | دالة |
| `ارقام_هواتف_فونينومبيرماتشير_فون_رقم_طابق` | `phonenumbers.phonenumbermatcher.PhoneNumberMatch` | دالة |
| `ارقام_هواتف_فونينومبيرماتشير_فون_رقم_ماتشير` | `phonenumbers.phonenumbermatcher.PhoneNumberMatcher` | دالة |
| `ارقام_هواتف_فونينومبيرماتشير_فون_رقم_ماتشير_التالي` | `phonenumbers.phonenumbermatcher.PhoneNumberMatcher.next` | دالة |
| `ارقام_هواتف_فونينومبيرماتشير_فون_رقم_ماتشير_يملك_التالي` | `phonenumbers.phonenumbermatcher.PhoneNumberMatcher.has_next` | دالة |
| `ارقام_هواتف_فونينومبيرماتشير_لينينسي` | `phonenumbers.phonenumbermatcher.Leniency` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_بارس` | `phonenumbers.phonenumberutil.parse` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ترونكات_تو_لونج_رقم` | `phonenumbers.phonenumberutil.truncate_too_long_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_رقم_بارس_استثناء` | `phonenumbers.phonenumberutil.NumberParseException` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_رقم_نوع` | `phonenumbers.phonenumberutil.number_type` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ريجيون_كود_فور_رقم` | `phonenumbers.phonenumberutil.region_code_for_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ريجيون_كود_فور_كاونتري_كود` | `phonenumbers.phonenumberutil.region_code_for_country_code` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ريجيون_كوديس_فور_كاونتري_كود` | `phonenumbers.phonenumberutil.region_codes_for_country_code` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_سوبورتيد_أنواع_فور_ريجيون` | `phonenumbers.phonenumberutil.supported_types_for_region` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_سوبورتيد_أنواع_فور_نون_جيو_ينتيتي` | `phonenumbers.phonenumberutil.supported_types_for_non_geo_entity` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_سوبورتيد_كالينج_كوديس` | `phonenumbers.phonenumberutil.supported_calling_codes` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع` | `phonenumbers.phonenumberutil.MatchType` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع_إلى_نص` | `phonenumbers.phonenumberutil.MatchType.to_string` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_طول_من_جيوجرافيكال_اري_كود` | `phonenumbers.phonenumberutil.length_of_geographical_area_code` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_طول_من_ناتيونال_ديستيناتيون_كود` | `phonenumbers.phonenumberutil.length_of_national_destination_code` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة` | `phonenumbers.phonenumberutil.ValidationResult` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_إلى_نص` | `phonenumbers.phonenumberutil.ValidationResult.to_string` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_اوت_من_كاونتري_كالينج_رقم` | `phonenumbers.phonenumberutil.format_out_of_country_calling_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_اوت_من_كاونتري_كيبينج_الفا_تشارس` | `phonenumbers.phonenumberutil.format_out_of_country_keeping_alpha_chars` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_حسب_باتيرن` | `phonenumbers.phonenumberutil.format_by_pattern` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_رقم` | `phonenumbers.phonenumberutil.format_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_رقم_فور_موبيل_ديالينج` | `phonenumbers.phonenumberutil.format_number_for_mobile_dialing` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_ناتيونال_رقم_ويث_بريفيريد_كارير_كود` | `phonenumbers.phonenumberutil.format_national_number_with_preferred_carrier_code` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_ناتيونال_رقم_ويث_كارير_كود` | `phonenumbers.phonenumberutil.format_national_number_with_carrier_code` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فورمات_ين_وريجينال_فورمات` | `phonenumbers.phonenumberutil.format_in_original_format` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_فورمات` | `phonenumbers.phonenumberutil.PhoneNumberFormat` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_فورمات_إلى_نص` | `phonenumbers.phonenumberutil.PhoneNumberFormat.to_string` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع` | `phonenumbers.phonenumberutil.PhoneNumberType` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_إلى_نص` | `phonenumbers.phonenumberutil.PhoneNumberType.to_string` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_قيم` | `phonenumbers.phonenumberutil.PhoneNumberType.values` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_كان_بي_ينتيرناتيونالي_دياليد` | `phonenumbers.phonenumberutil.can_be_internationally_dialled` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_كاونتري_كود_فور_ريجيون` | `phonenumbers.phonenumberutil.country_code_for_region` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_كاونتري_كود_فور_فاليد_ريجيون` | `phonenumbers.phonenumberutil.country_code_for_valid_region` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_كاونتري_موبيل_توكين` | `phonenumbers.phonenumberutil.country_mobile_token` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_كونفيرت_الفا_تشاراكتيرس_ين_رقم` | `phonenumbers.phonenumberutil.convert_alpha_characters_in_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ناتيونال_سيجنيفيكانت_رقم` | `phonenumbers.phonenumberutil.national_significant_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ند_بريفيكس_فور_ريجيون` | `phonenumbers.phonenumberutil.ndd_prefix_for_region` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_نورماليز_ديالابل_تشارس_فقط` | `phonenumbers.phonenumberutil.normalize_diallable_chars_only` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_نورماليز_ديجيتس_فقط` | `phonenumbers.phonenumberutil.normalize_digits_only` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_الفا_رقم` | `phonenumbers.phonenumberutil.is_alpha_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_بوسيبل_رقم` | `phonenumbers.phonenumberutil.is_possible_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_بوسيبل_رقم_فور_نوع` | `phonenumbers.phonenumberutil.is_possible_number_for_type` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_بوسيبل_رقم_فور_نوع_ويث_ريسون` | `phonenumbers.phonenumberutil.is_possible_number_for_type_with_reason` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_بوسيبل_رقم_نص` | `phonenumbers.phonenumberutil.is_possible_number_string` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_بوسيبل_رقم_ويث_ريسون` | `phonenumbers.phonenumberutil.is_possible_number_with_reason` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_رقم_جيوجرافيكال` | `phonenumbers.phonenumberutil.is_number_geographical` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_رقم_طابق` | `phonenumbers.phonenumberutil.is_number_match` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_رقم_نوع_جيوجرافيكال` | `phonenumbers.phonenumberutil.is_number_type_geographical` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_فاليد_رقم` | `phonenumbers.phonenumberutil.is_valid_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_فاليد_رقم_فور_ريجيون` | `phonenumbers.phonenumberutil.is_valid_number_for_region` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_موبيل_رقم_بورتابل_ريجيون` | `phonenumbers.phonenumberutil.is_mobile_number_portable_region` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_هل_نانبا_كاونتري` | `phonenumbers.phonenumberutil.is_nanpa_country` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_يكسامبل_رقم` | `phonenumbers.phonenumberutil.example_number` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_يكسامبل_رقم_فور_نوع` | `phonenumbers.phonenumberutil.example_number_for_type` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_يكسامبل_رقم_فور_نون_جيو_ينتيتي` | `phonenumbers.phonenumberutil.example_number_for_non_geo_entity` | دالة |
| `ارقام_هواتف_فونينومبيروتيل_ينفاليد_يكسامبل_رقم` | `phonenumbers.phonenumberutil.invalid_example_number` | دالة |
| `ارقام_هواتف_كارير_اسم_فور_رقم` | `phonenumbers.carrier.name_for_number` | دالة |
| `ارقام_هواتف_كارير_اسم_فور_فاليد_رقم` | `phonenumbers.carrier.name_for_valid_number` | دالة |
| `ارقام_هواتف_كارير_ساف_ديسبلي_اسم` | `phonenumbers.carrier.safe_display_name` | دالة |
| `ارقام_هواتف_وتيل_برنت` | `phonenumbers.util.prnt` | دالة |
| `ارقام_هواتف_وتيل_ربر` | `phonenumbers.util.rpr` | دالة |
| `ارقام_هواتف_وتيل_فورك_ونيكود` | `phonenumbers.util.force_unicode` | دالة |
| `ارقام_هواتف_وتيل_موتاتينج_ميثود` | `phonenumbers.util.mutating_method` | دالة |
| `ارقام_هواتف_وتيل_ونيكود_ميكسين` | `phonenumbers.util.UnicodeMixin` | دالة |
| `ارقام_هواتف_وتيل_يموتابل_ميكسين` | `phonenumbers.util.ImmutableMixin` | دالة |
| `ارقام_هواتف_ونيكود_وتيل_بلوك` | `phonenumbers.unicode_util.Block` | دالة |
| `ارقام_هواتف_ونيكود_وتيل_بلوك_جلب` | `phonenumbers.unicode_util.Block.get` | دالة |
| `ارقام_هواتف_ونيكود_وتيل_ديجيت` | `phonenumbers.unicode_util.digit` | دالة |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري` | `phonenumbers.unicode_util.Category` | دالة |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_جلب` | `phonenumbers.unicode_util.Category.get` | دالة |
| `ارقام_هواتف_ونيكود_وتيل_هل_ليتير` | `phonenumbers.unicode_util.is_letter` | دالة |
| `ارقام_هواتف_اسياوتيبيفورماتير_U_EMPTY_نص` | `phonenumbers.asyoutypeformatter.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_اسياوتيبيفورماتير_U_SPACE` | `phonenumbers.asyoutypeformatter.U_SPACE` | ثابت |
| `ارقام_هواتف_اسياوتيبيفورماتير_ريجيون_CODE_FOR_NON_GEO_ينتيتي` | `phonenumbers.asyoutypeformatter.REGION_CODE_FOR_NON_GEO_ENTITY` | ثابت |
| `ارقام_هواتف_بريفيكس_U_EMPTY_نص` | `phonenumbers.prefix.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_بريفيكس_U_PLUS` | `phonenumbers.prefix.U_PLUS` | ثابت |
| `ارقام_هواتف_تزداتا_تيميزون_الأطول_بريفيكس` | `phonenumbers.tzdata.TIMEZONE_LONGEST_PREFIX` | ثابت |
| `ارقام_هواتف_تيميزون_U_PLUS` | `phonenumbers.timezone.U_PLUS` | ثابت |
| `ارقام_هواتف_تيميزون_تيميزون_الأطول_بريفيكس` | `phonenumbers.timezone.TIMEZONE_LONGEST_PREFIX` | ثابت |
| `ارقام_هواتف_تيميزون_ونكنون_تيميزون` | `phonenumbers.timezone.UNKNOWN_TIMEZONE` | ثابت |
| `ارقام_هواتف_جيوداتا_جيوكود_الأطول_بريفيكس` | `phonenumbers.geodata.GEOCODE_LONGEST_PREFIX` | ثابت |
| `ارقام_هواتف_جيوكودير_U_EMPTY_نص` | `phonenumbers.geocoder.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_جيوكودير_جيوكود_الأطول_بريفيكس` | `phonenumbers.geocoder.GEOCODE_LONGEST_PREFIX` | ثابت |
| `ارقام_هواتف_ريجيون_CODE_FOR_NON_GEO_ينتيتي` | `phonenumbers.REGION_CODE_FOR_NON_GEO_ENTITY` | ثابت |
| `ارقام_هواتف_شورتنومبيرينفو_U_EMPTY_نص` | `phonenumbers.shortnumberinfo.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_شورتنومبيرينفو_شورت_رقم_كوست_TOLL_FREE` | `phonenumbers.shortnumberinfo.ShortNumberCost.TOLL_FREE` | ثابت |
| `ارقام_هواتف_شورتنومبيرينفو_شورت_رقم_كوست_بريميوم_RATE` | `phonenumbers.shortnumberinfo.ShortNumberCost.PREMIUM_RATE` | ثابت |
| `ارقام_هواتف_شورتنومبيرينفو_شورت_رقم_كوست_ستاندارد_RATE` | `phonenumbers.shortnumberinfo.ShortNumberCost.STANDARD_RATE` | ثابت |
| `ارقام_هواتف_شورتنومبيرينفو_شورت_رقم_كوست_ونكنون_COST` | `phonenumbers.shortnumberinfo.ShortNumberCost.UNKNOWN_COST` | ثابت |
| `ارقام_هواتف_فونيميتاداتا_ريجيون_CODE_FOR_NON_GEO_ينتيتي` | `phonenumbers.phonemetadata.REGION_CODE_FOR_NON_GEO_ENTITY` | ثابت |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك_FROM_افتراضي_كاونتري` | `phonenumbers.phonenumber.CountryCodeSource.FROM_DEFAULT_COUNTRY` | ثابت |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك_FROM_رقم_WITH_IDD` | `phonenumbers.phonenumber.CountryCodeSource.FROM_NUMBER_WITH_IDD` | ثابت |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك_FROM_رقم_WITH_PLUS_SIGN` | `phonenumbers.phonenumber.CountryCodeSource.FROM_NUMBER_WITH_PLUS_SIGN` | ثابت |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك_FROM_رقم_ويثاوت_PLUS_SIGN` | `phonenumbers.phonenumber.CountryCodeSource.FROM_NUMBER_WITHOUT_PLUS_SIGN` | ثابت |
| `ارقام_هواتف_فونينومبير_كاونتري_كود_ساورك_ونسبيسيفيد` | `phonenumbers.phonenumber.CountryCodeSource.UNSPECIFIED` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_DASH` | `phonenumbers.phonenumbermatcher.U_DASH` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_EMPTY_نص` | `phonenumbers.phonenumbermatcher.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_SLASH` | `phonenumbers.phonenumbermatcher.U_SLASH` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_X_LOWER` | `phonenumbers.phonenumbermatcher.U_X_LOWER` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_X_UPPER` | `phonenumbers.phonenumbermatcher.U_X_UPPER` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_بيرسينت` | `phonenumbers.phonenumbermatcher.U_PERCENT` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_U_سيميكولون` | `phonenumbers.phonenumbermatcher.U_SEMICOLON` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_لينينسي_EXACT_جراوبينج` | `phonenumbers.phonenumbermatcher.Leniency.EXACT_GROUPING` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_لينينسي_VALID` | `phonenumbers.phonenumbermatcher.Leniency.VALID` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_لينينسي_بوسيبل` | `phonenumbers.phonenumbermatcher.Leniency.POSSIBLE` | ثابت |
| `ارقام_هواتف_فونينومبيرماتشير_لينينسي_صارم_جراوبينج` | `phonenumbers.phonenumbermatcher.Leniency.STRICT_GROUPING` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_U_DASH` | `phonenumbers.phonenumberutil.U_DASH` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_U_EMPTY_نص` | `phonenumbers.phonenumberutil.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_U_SPACE` | `phonenumbers.phonenumberutil.U_SPACE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_U_TILDE` | `phonenumbers.phonenumberutil.U_TILDE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_U_ZERO` | `phonenumbers.phonenumberutil.U_ZERO` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_U_سيميكولون` | `phonenumbers.phonenumberutil.U_SEMICOLON` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_رقم_بارس_استثناء_NOT_A_رقم` | `phonenumbers.phonenumberutil.NumberParseException.NOT_A_NUMBER` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_رقم_بارس_استثناء_TOO_LONG` | `phonenumbers.phonenumberutil.NumberParseException.TOO_LONG` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_رقم_بارس_استثناء_TOO_SHORT_AFTER_IDD` | `phonenumbers.phonenumberutil.NumberParseException.TOO_SHORT_AFTER_IDD` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_رقم_بارس_استثناء_TOO_SHORT_NSN` | `phonenumbers.phonenumberutil.NumberParseException.TOO_SHORT_NSN` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_رقم_بارس_استثناء_ينفاليد_كاونتري_CODE` | `phonenumbers.phonenumberutil.NumberParseException.INVALID_COUNTRY_CODE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_ريجيون_CODE_FOR_NON_GEO_ينتيتي` | `phonenumbers.phonenumberutil.REGION_CODE_FOR_NON_GEO_ENTITY` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع_EXACT_MATCH` | `phonenumbers.phonenumberutil.MatchType.EXACT_MATCH` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع_NOT_A_رقم` | `phonenumbers.phonenumberutil.MatchType.NOT_A_NUMBER` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع_NO_MATCH` | `phonenumbers.phonenumberutil.MatchType.NO_MATCH` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع_NSN_MATCH` | `phonenumbers.phonenumberutil.MatchType.NSN_MATCH` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_طابق_نوع_SHORT_NSN_MATCH` | `phonenumbers.phonenumberutil.MatchType.SHORT_NSN_MATCH` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_IS_بوسيبل` | `phonenumbers.phonenumberutil.ValidationResult.IS_POSSIBLE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_IS_بوسيبل_LOCAL_ONLY` | `phonenumbers.phonenumberutil.ValidationResult.IS_POSSIBLE_LOCAL_ONLY` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_TOO_LONG` | `phonenumbers.phonenumberutil.ValidationResult.TOO_LONG` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_TOO_SHORT` | `phonenumbers.phonenumberutil.ValidationResult.TOO_SHORT` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_ينفاليد_طول` | `phonenumbers.phonenumberutil.ValidationResult.INVALID_LENGTH` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فاليداتيون_نتيجة_ينفاليد_كاونتري_CODE` | `phonenumbers.phonenumberutil.ValidationResult.INVALID_COUNTRY_CODE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_فورمات_E164` | `phonenumbers.phonenumberutil.PhoneNumberFormat.E164` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_فورمات_رفك396` | `phonenumbers.phonenumberutil.PhoneNumberFormat.RFC3966` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_فورمات_ناتيونال` | `phonenumbers.phonenumberutil.PhoneNumberFormat.NATIONAL` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_فورمات_ينتيرناتيونال` | `phonenumbers.phonenumberutil.PhoneNumberFormat.INTERNATIONAL` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_FIXED_LINE` | `phonenumbers.phonenumberutil.PhoneNumberType.FIXED_LINE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_FIXED_LINE_OR_موبيل` | `phonenumbers.phonenumberutil.PhoneNumberType.FIXED_LINE_OR_MOBILE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_PAGER` | `phonenumbers.phonenumberutil.PhoneNumberType.PAGER` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_TOLL_FREE` | `phonenumbers.phonenumberutil.PhoneNumberType.TOLL_FREE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_UAN` | `phonenumbers.phonenumberutil.PhoneNumberType.UAN` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_VOIP` | `phonenumbers.phonenumberutil.PhoneNumberType.VOIP` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_بريميوم_RATE` | `phonenumbers.phonenumberutil.PhoneNumberType.PREMIUM_RATE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_بيرسونال_رقم` | `phonenumbers.phonenumberutil.PhoneNumberType.PERSONAL_NUMBER` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_شاريد_COST` | `phonenumbers.phonenumberutil.PhoneNumberType.SHARED_COST` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_فويسيميل` | `phonenumbers.phonenumberutil.PhoneNumberType.VOICEMAIL` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_موبيل` | `phonenumbers.phonenumberutil.PhoneNumberType.MOBILE` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_فون_رقم_نوع_ونكنون` | `phonenumbers.phonenumberutil.PhoneNumberType.UNKNOWN` | ثابت |
| `ارقام_هواتف_فونينومبيروتيل_ونكنون_ريجيون` | `phonenumbers.phonenumberutil.UNKNOWN_REGION` | ثابت |
| `ارقام_هواتف_كارير_U_EMPTY_نص` | `phonenumbers.carrier.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_كارير_كارير_الأطول_بريفيكس` | `phonenumbers.carrier.CARRIER_LONGEST_PREFIX` | ثابت |
| `ارقام_هواتف_كاريرداتا_كارير_الأطول_بريفيكس` | `phonenumbers.carrierdata.CARRIER_LONGEST_PREFIX` | ثابت |
| `ارقام_هواتف_وتيل_U_DASH` | `phonenumbers.util.U_DASH` | ثابت |
| `ارقام_هواتف_وتيل_U_EMPTY_نص` | `phonenumbers.util.U_EMPTY_STRING` | ثابت |
| `ارقام_هواتف_وتيل_U_PLUS` | `phonenumbers.util.U_PLUS` | ثابت |
| `ارقام_هواتف_وتيل_U_SLASH` | `phonenumbers.util.U_SLASH` | ثابت |
| `ارقام_هواتف_وتيل_U_SPACE` | `phonenumbers.util.U_SPACE` | ثابت |
| `ارقام_هواتف_وتيل_U_STAR` | `phonenumbers.util.U_STAR` | ثابت |
| `ارقام_هواتف_وتيل_U_TILDE` | `phonenumbers.util.U_TILDE` | ثابت |
| `ارقام_هواتف_وتيل_U_X_LOWER` | `phonenumbers.util.U_X_LOWER` | ثابت |
| `ارقام_هواتف_وتيل_U_X_UPPER` | `phonenumbers.util.U_X_UPPER` | ثابت |
| `ارقام_هواتف_وتيل_U_ZERO` | `phonenumbers.util.U_ZERO` | ثابت |
| `ارقام_هواتف_وتيل_U_بيرسينت` | `phonenumbers.util.U_PERCENT` | ثابت |
| `ارقام_هواتف_وتيل_U_سيميكولون` | `phonenumbers.util.U_SEMICOLON` | ثابت |
| `ارقام_هواتف_ونكنون_ريجيون` | `phonenumbers.UNKNOWN_REGION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_CLOSE_بونكتواتيون` | `phonenumbers.unicode_util.Category.CLOSE_PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_DASH_بونكتواتيون` | `phonenumbers.unicode_util.Category.DASH_PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_FINAL_بونكتواتيون` | `phonenumbers.unicode_util.Category.FINAL_PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_LINE_سيباراتور` | `phonenumbers.unicode_util.Category.LINE_SEPARATOR` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_MARK` | `phonenumbers.unicode_util.Category.MARK` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_MATH_سيمبول` | `phonenumbers.unicode_util.Category.MATH_SYMBOL` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_NON_سباسينج_MARK` | `phonenumbers.unicode_util.Category.NON_SPACING_MARK` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_NOT_اسيجنيد` | `phonenumbers.unicode_util.Category.NOT_ASSIGNED` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_OPEN_بونكتواتيون` | `phonenumbers.unicode_util.Category.OPEN_PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_OTHER` | `phonenumbers.unicode_util.Category.OTHER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_OTHER_بونكتواتيون` | `phonenumbers.unicode_util.Category.OTHER_PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_OTHER_رقم` | `phonenumbers.unicode_util.Category.OTHER_NUMBER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_OTHER_سيمبول` | `phonenumbers.unicode_util.Category.OTHER_SYMBOL` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_OTHER_ليتير` | `phonenumbers.unicode_util.Category.OTHER_LETTER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_SPACE_سيباراتور` | `phonenumbers.unicode_util.Category.SPACE_SEPARATOR` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_باراجراف_سيباراتور` | `phonenumbers.unicode_util.Category.PARAGRAPH_SEPARATOR` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_بريفات_USE` | `phonenumbers.unicode_util.Category.PRIVATE_USE` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_بونكتواتيون` | `phonenumbers.unicode_util.Category.PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_تيتليكاس_ليتير` | `phonenumbers.unicode_util.Category.TITLECASE_LETTER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_ديسيمال_DIGIT_رقم` | `phonenumbers.unicode_util.Category.DECIMAL_DIGIT_NUMBER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_رقم` | `phonenumbers.unicode_util.Category.NUMBER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_سباسينج_كومبينينج_MARK` | `phonenumbers.unicode_util.Category.SPACING_COMBINING_MARK` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_سوروجات` | `phonenumbers.unicode_util.Category.SURROGATE` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_سيباراتور` | `phonenumbers.unicode_util.Category.SEPARATOR` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_سيمبول` | `phonenumbers.unicode_util.Category.SYMBOL` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_فورمات` | `phonenumbers.unicode_util.Category.FORMAT` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_كورينسي_سيمبول` | `phonenumbers.unicode_util.Category.CURRENCY_SYMBOL` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_كونترول` | `phonenumbers.unicode_util.Category.CONTROL` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_كونيكتور_بونكتواتيون` | `phonenumbers.unicode_util.Category.CONNECTOR_PUNCTUATION` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_لويركاس_ليتير` | `phonenumbers.unicode_util.Category.LOWERCASE_LETTER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_ليتير` | `phonenumbers.unicode_util.Category.LETTER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_ليتير_رقم` | `phonenumbers.unicode_util.Category.LETTER_NUMBER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_موديفير_سيمبول` | `phonenumbers.unicode_util.Category.MODIFIER_SYMBOL` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_موديفير_ليتير` | `phonenumbers.unicode_util.Category.MODIFIER_LETTER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_وبيركاس_ليتير` | `phonenumbers.unicode_util.Category.UPPERCASE_LETTER` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_ينكلوسينج_MARK` | `phonenumbers.unicode_util.Category.ENCLOSING_MARK` | ثابت |
| `ارقام_هواتف_ونيكود_وتيل_كاتيجوري_ينيتيال_بونكتواتيون` | `phonenumbers.unicode_util.Category.INITIAL_PUNCTUATION` | ثابت |
