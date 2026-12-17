# ARJUN GROUP GitHub Launch

यो GitHub Pages मा launch गर्न मिल्ने static front-end preview हो।

## GitHub बाट launch गर्ने तरिका
1. GitHub मा नयाँ repository बनाउनुहोस्।
2. यस ZIP भित्रको `index.html` र `README.md` repository को मुख्य (root) भागमा upload गर्नुहोस्।
3. Repository मा **Settings → Pages** खोल्नुहोस्।
4. **Deploy from a branch** छान्नुहोस्।
5. Branch `main` र folder `/ (root)` छानेर **Save** गर्नुहोस्।
6. GitHub ले दिएको Pages URL खोल्नुहोस्।

## महत्त्वपूर्ण सीमा
यो अहिलेको GitHub launch संस्करण हो। कारोबार रेकर्ड यही browser को Local Storage मा मात्र रहन्छ। अर्को कम्प्युटर/मोबाइलमा आफैँ sync हुँदैन। वास्तविक shared database, सुरक्षित login/roles, server-side backup र production accounting का लागि backend जोड्नुपर्छ। Dashboard मा देखाइने रकमहरू वास्तविक कारोबार नभएसम्म शून्य हुन्छन्।
