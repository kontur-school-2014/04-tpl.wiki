static readonly Regex catalogUrlRegex = new Regex(@"<li><a href=""(/catalog/russia/.+?)"">", RegexOptions.Compiled);
static readonly Regex cityUrlRegex = new Regex(@"<a href=""(/city/daily/.+)""", RegexOptions.Compiled);

static readonly Regex cityNameRegex = new Regex(@"<h3 class=""type.+"">(.*?)</h3>", RegexOptions.Compiled);
static readonly Regex cityTemperatureRegex = new Regex(@"<dd class='value m_temp c'>(.*?)<span", RegexOptions.Compiled);