```c#
 private static string NormalizeStreet(string street)
        {
            if (string.IsNullOrWhiteSpace(street))
            {
                return string.Empty;
            }

            var stringBuilder = new StringBuilder(street.ToLower());
            stringBuilder.Replace("str.", string.Empty);
            stringBuilder.Replace("straße", string.Empty);
            stringBuilder.Replace("strasse", string.Empty);
            stringBuilder.Replace("strase", string.Empty);

            var normalizedStreet = stringBuilder.ToString();
            normalizedStreet = RemoveNumbers(normalizedStreet);
            normalizedStreet = RemoveNonLetters(normalizedStreet);
            normalizedStreet  = NormalizeCharacters(normalizedStreet);

            return normalizedStreet;
        }

        private static string RemoveNumbers(string value)
        {
            return Regex.Replace(value, @"\d", string.Empty);
        }
```
