using UnityEngine;
using UnityEngine.Localization.Settings;

public class LanguageManager : MonoBehaviour
{
    // تغيير اللغة عند النقر على زر
    public void ChangeLanguage(int languageID)
    {
        LocalizationSettings.SelectedLocale = LocalizationSettings.AvailableLocales.Locales[languageID];
    }

    // الحصول على النص المترجم عبر المفتاح
    public string GetTranslatedText(string key)
    {
        var localizedString = new UnityEngine.LocalizedString("UI Text", key);
        return localizedString.GetLocalizedString();
    }
}