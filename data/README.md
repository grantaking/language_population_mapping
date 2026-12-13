# Globe data

`index.html` reads these CSV files when the page loads. Edit a file, commit it, and the live map picks up the change on the next GitHub Pages deploy. Nothing in `index.html` needs to change.

The first four files describe the map as it is now ("Current"). `population_by_year.csv` and `speakers_by_year.csv` drive the **Population year** switch (1980, 2000, 2050); if either is missing, the switch is hidden and the map works as before. `gdp_by_year.csv` and `world_by_year.csv` add GDP and world shares to the selection panel; if they are missing, those figures are left out.

All files are UTF-8. If you edit them in Excel, save with **File > Save As > CSV UTF-8**, otherwise accented region names (Québec, Bayan-Ölgiy, Đông Bắc) get mangled and stop matching the map. Spreadsheet apps that add or drop the byte-order mark are fine; the page handles both.

Blank cells mean "no value". Booleans accept TRUE/FALSE (also yes/no, 1/0).

## languages.csv

One row per language.

| column | meaning |
|---|---|
| `language` | Name used everywhere else in the data. Must match exactly. |
| `family` | Group heading in the legend. |
| `legend_order` | Position in the legend (any increasing numbers work; gaps are fine). Families appear in the order of their first language. Leave blank to keep a language out of the legend. |
| `color` | Hex color for the map and legend (see "How the colors were chosen" below). |
| `native_millions`, `total_millions` | Global speaker counts shown in the tooltip and summed in the selection panel. |
| `merge_into` | If filled, this language is drawn as the named language instead (for example `Hindi` with `merge_into = Hindustani`). The merged-into language needs its own row with its own color, counts, and legend position. The member row's color and counts are kept for reference but are not shown. Clear this cell to split a language back out (and give it a `legend_order`). |
| `arabic_dialect` | TRUE for Arabic varieties. When Modern Standard Arabic is selected, these regions get the MSA tint, but only in countries that have a Modern Standard Arabic row in `second_language.csv` (so Chadian Arabic regions are not covered by MSA). Each variety spoken where MSA is marked (all except Chadian Arabic) is also paired with Modern Standard Arabic: hovering over or selecting a variety highlights MSA too, and a selected variety's totals include MSA's speakers, GDP and area (each region still counted once). MSA can also be selected on its own. |

A language appears in the legend only if some region uses it or it has rows in `second_language.csv`.

### How the colors were chosen

`tools/recolor.py` sets the colors from a language family tree:

- **Hue follows the family tree.** Each family has its own hue band. Its languages are laid out branch by branch along the band, with wider gaps between higher-level branches, so close relatives get close hues. Some families get a distinct band so they read as one group: Niger-Congo greens, Nilo-Saharan indigo, Berber orange (set well apart from the Semitic rose) and Austroasiatic orchid (set apart from the Sino-Tibetan greens).
- **Arabic varieties shade into each other.** They share one narrow rose band. Hue follows the longitude and lightness the latitude of where each variety is mostly spoken, so neighbours differ only slightly and the colors run in a gradient (Moroccan, Algerian, Tunisian, Libyan, Egyptian, and on east to Omani). Modern Standard Arabic keeps its darker red.
- **Lightness and saturation keep neighbours apart.** Within its hue, each language gets the lightness and saturation that make it easiest to tell apart from the languages it borders on the map (`tools/language_adjacency.js` finds the borders). Large languages avoid the lightest and darkest shades.
- **Kept as they were:** the European families (Romance, Germanic, Slavic, Baltic, Greek, Albanian, Uralic), Armenian, Japanese, Korean, Mandarin and Modern Standard Arabic.
- **Grey:** Basque, the Caucasian languages, Georgian, Hmong and the indigenous languages of the Americas. Bordering grey languages get different shades.

To recolor after adding a language, give it a place in the tree in `tools/recolor.py` and run `node tools/language_adjacency.js` then `python3 tools/recolor.py` from the folder that contains `data/`. To recolor only some families and leave the rest as they are, name them: `python3 tools/recolor.py Semitic Austroasiatic`. Or just type a color into this column by hand.

## countries.csv

One row per country or territory.

| column | meaning |
|---|---|
| `iso3` | Lowercase three-letter code (plus `somld` for Somaliland). |
| `country` | Readable name. Not used by the map. |
| `default_language` | Plurality language for every region in the country that has no language of its own in `regions.csv`. |
| `national_density_per_km2` | Fallback density for regions without a usable population figure: the UN 2026 population divided by the country's total area on the map. |
| `national_population_thousands` | UN World Population Prospects 2024 estimate for 2026. Used to sanity-check region populations (see below). |
| `geometry` | `admin1` = drawn region by region from the datamaps province files. `country` = drawn as one shape from the world-atlas country layer, for places with no province file. |
| `atlas_names` | For `geometry = country` only: the name(s) of the shape in the world-atlas layer, separated by `|`. The first name is the region name used in `regions.csv` and `second_language.csv`. |

To add a country that has a datamaps province file, add a row with `geometry = admin1`, then add its regions to `regions.csv` (optional; regions not listed just use the default language and national density).

## regions.csv

One row per admin-1 region (province, state, oblast, and so on).

| column | meaning |
|---|---|
| `iso3` | Country code from `countries.csv`. |
| `region` | Region name exactly as it appears in the map files. Do not rename these; a changed name will no longer match a shape. |
| `language` | Plurality language for this region. Blank = use the country's `default_language`. |
| `language_source` | Why the region has that language: the census, survey or reference used, with figures where available. Not read by the map. |
| `population_thousands` | Region population in thousands, estimated for 2026 (see below). Blank = use the national density. |
| `population_year` | Year of the underlying census or estimate, before it was brought forward to 2026. |
| `population_source` | Where the figure comes from: the source unit's name, its Wikidata item or the census table it was taken from, and any adjustment (a share by area, a city subtracted from its county, two units added together). Not read by the map. |
| `exclude` | TRUE to leave the region off the map. |

**How height is computed:** if a region has a population and it is less than 80% of its country's national population, density = population / region area. Otherwise the region uses `national_density_per_km2`. (The 80% check screens out bad source figures that equal a whole country's population.) When several shapes share one region name (an island group, or a city and province drawn separately under one name), their areas are added together. Heights are then scaled so the 97th-percentile density is the tallest.

### How the region populations were built

1. **Matching.** Each map region was matched to Natural Earth 10m admin-1 units by overlapping area. Natural Earth carries each unit's ISO 3166-2 code and Wikidata item.
2. **Figures.** For each unit, the latest population statement on Wikidata was taken, looked up by ISO code and by Natural Earth's link, with the better name match kept. Stale codes and wrong links were checked by hand (Morocco's ISO codes were reassigned in 2015, so its pre-2015 regions use census tables instead). Vietnam uses figures from before its 2025 province merger, because the map shows the old provinces.
3. **Census tables.** Where Wikidata has no figure or the map shows older borders, figures come from census tables on Wikipedia and statoids.com, listed in `tools/hand_pops.csv` (by Natural Earth unit) and `tools/hand_map_pops.csv` (by map region). Former regions are rebuilt by adding up their present-day parts, for example Ghana's pre-2019 Northern Region = Northern + Savannah + North East.
4. **Clean-up.** A Wikidata item used by several units is shared by area. A city counted inside its county is subtracted from the county. Units still without a figure get a share of the remaining national total by area, capped at 3 times the national mean density; their source says so.
5. **2026 estimate.** Each figure is moved from its own year to 2026 with the country's UN growth over the same years, then every country is scaled so its regions add up to the UN 2026 total (except Somalia and Somaliland, which the UN reports together). For most countries the scaling is within a few percent; it is larger where the latest census is old (Libya, Eritrea), where only a proxy exists (Singapore, which uses each district's share of registered voters), or where districts were split after the census (Uganda).

Uninhabited regions (Bouvet Island, New Zealand's subantarctic islands, the Paracel Islands) are set to 0.

### How the plurality languages were checked (November 2026)

Every region was checked against the best available data, using one rule: the **main language spoken at home** where a census or large survey asks it, otherwise **mother tongue / first language**. Where a country publishes no language data at all (Nigeria, Iran, Myanmar and much of Africa), the language of the largest ethnic group in the census, or a standard regional reference, is used instead, and `language_source` says so.

The main results of the check:

- **Home language beats identity.** Barcelona, Tarragona, Bizkaia, Gipuzkoa, A Coruña and Pontevedra are Spanish-dominant at home, and Riga, Daugavpils and Rēzekne are Russian-dominant (2011 census). In the 2024 census, Bolivia's La Paz, Oruro, Chuquisaca and Cochabamba report Spanish as their main language.
- **Regional languages that were missing.** About 100 languages were added to the legend: Isan (counted as Lao), Northern and Southern Thai, Kenyan, Ugandan, Ghanaian, Guinean and Sierra Leonean languages, Kabyle, Tachelhit, Kanuri, Zarma, K'iche', Q'eqchi', Gagauz, Abkhaz, Luri, Gilaki, Mazandarani and others.
- **Cameroon's anglophone regions.** The North-West and South-West show English: Afrobarometer's 2022 survey found English is the household language of 16.6% of Cameroonians (French 49.4%), nearly all in those two regions.
- **Census corrections.** Examples: Islamabad is Punjabi (2023 census), Limpopo is Sepedi (2022 census), Lakshadweep is Malayalam, Taiwan is Mandarin except six Hokkien-leaning counties (2020 census), and Singapore is English (2020 census).
- **Ukraine.** Russian is shown only in the oblasts that Russia controls for the most part: Crimea, Sevastopol, Luhansk, Donetsk, Zaporizhzhia and Kherson (control from ukraine-war-analytics.com, February 2026). Every other oblast is Ukrainian. The Russian glow still covers the whole country as a second language.
- **Kosovo** is drawn as its own territory (Albanian; 2024 census population).
- **Peninsular Arabic** is grouped into four varieties: Gulf/Najdi (Gulf and Najdi), Hijazi, Omani and Yemeni (Sanaani, Ta'izzi-Adeni and Hadrami). The original rows stay in `languages.csv` with `merge_into`, so they can be split back out.
- **Known limits.**
  - The Philippines, Laos and parts of Indonesia keep their earlier assignments, because no newer province-level data was found.
  - The map's Callao shape also covers part of Puno, so it carries a single language.

`hand_lang_review.py` in `tools/` lists every change with its source.

Three Vietnamese rows (Đông Bắc, Đồng Bằng Sông Hồng, Đông Nam Bộ) carry regional names in the map files, but their shapes are the provinces of Bắc Kạn, Hưng Yên and Đồng Nai. They are now included and use those provinces' populations.

## second_language.csv

One row per second-language glow zone.

| column | meaning |
|---|---|
| `language` | The lingua franca (must match `languages.csv`; use the merged name, for example `Hindustani`). |
| `iso3` | Country. |
| `region` | Blank = the whole country glows. Filled = only that region (name must match `regions.csv` exactly). |
| `year` | Optional. Blank = the marking applies in every year. `2050` = a projected lingua franca, shown only on the 2050 map and counted only in 2050 lingua franca GDP and area. `-2050` = a lingua franca being given up by choice: shown in every year except 2050. |

Regions where the language is already the plurality language show the full highlight instead of the glow, so a whole-country row is safe even when the language is native in part of that country.

In the European Union, English follows the same 40% rule as the other languages, using the share of people who can hold a conversation in English in Special Eurobarometer 540 (2024). It glows in the Netherlands (86%), Malta (79%), Sweden (76%), Denmark (73%), Cyprus (67%), Luxembourg (60%), Finland (53%), Belgium (49%), Slovenia (45%), Estonia (44%) and Germany (42%); Ireland has English as its main language. Outside the EU, English glows in the countries rated "very high" or "high" proficiency (a score of 550 or more) in the EF English Proficiency Index 2026: Norway, South Africa, Zimbabwe, Kenya, Nigeria, Serbia, Malaysia, the Philippines, Argentina, Switzerland and Honduras. EF's "high" band is a lower bar than 40% conversational: several EU countries it rates "high" have far less, such as Romania (16%), Hungary (19%) and Poland (22%), which is why EU countries use the survey instead. Hong Kong is also marked: the EF index rates it only "moderate", but 58.7% of residents can speak English (2021 census), which passes the 40% rule used for the other languages. Two Indian territories pass the same 40% rule in the 2011 census: Goa (41.8% speak English) and Chandigarh (41.6%). Ghana is marked using literacy as the stand-in, as for Modern Standard Arabic: in the 2010 census about 55% of adults could read and write English (16.4% English only, 38.2% English and a Ghanaian language), and literacy has risen since (69.8% in 2021). Brunei is also marked: English has been the medium of instruction for most subjects from the fourth year of primary school since 1985 (and for maths and science from the first year since 2009), and it is spoken by a majority of the population. So does Israel: in the Central Bureau of Statistics Social Survey only 30% of non-Haredi men and 35% of non-Haredi women said they could not hold a routine conversation in English, which keeps the national share above 40% even though Haredi and Arab citizens speak less English. Iceland is also marked: in a Statistics Iceland survey 98% of adults said they knew English. Greenland is not: most people speak only Greenlandic, Danish is the main second language, and schools teach in Greenlandic and Danish, with English as an additional subject. No other country is marked, even where English is an official language (for example the rest of India, or Zambia). The index does not rank countries where English is the main language, so the two Canadian regions where it is a second language (Quebec and Nunavut) are kept. The index is based on volunteer test-takers, so it tends to overstate proficiency.

Hindustani (Hindi and Urdu) follows the 40% rule too. In India it glows in the states and territories where at least 40% of people speak Hindi as a first, second or third language (2011 census, the latest with language data) and Hindi is not already the main language: Andaman and Nicobar (80%), Daman and Diu (76%), Arunachal Pradesh (63%), Dadra and Nagar Haveli (58%), Goa (53%), Maharashtra (52%), Punjab (51%), Sikkim (48%), Gujarat (44%) and Jammu and Kashmir. In Jammu and Kashmir Hindi alone is 38%, but adding the Kashmiri speakers who gave Urdu as a second language brings Hindi or Urdu to roughly 58%. It does not glow in the other states, where Hindi is below 40% (from 25% in Assam down to 2% in Tamil Nadu). Pakistan is kept as a whole: its census records only mother tongue, but Urdu is the language of schooling and literacy is above 40% in every province (2023 census, from 42% in Balochistan to 66% in Punjab). Nepal is kept because Hindi is widely understood there, although its 2021 census, which allows only one second language, records Hindi as the second language of under 1%.

French glows where at least 40% of the population is francophone, according to the OIF report La Langue française dans le monde (2026 edition, estimates for 2025): Luxembourg (90%), Belgium (77%), Congo (74%), Gabon (68%), Switzerland (67%), Tunisia (63%), DR Congo (60%), Côte d'Ivoire (52%), Benin (52%), Djibouti (50%), Morocco (48%), Cameroon (47%), Senegal (45%), Burkina Faso (43%), Algeria (42%), Haiti (42%), Mali (41%) and Togo (41%), plus two regions listed in the report: Saarland in Germany (43%) and New Brunswick in Canada (41%). Where the report gives a figure from its broader "method 2", which also counts children aged 6 to 9 who are learning to read in French, that figure is used; otherwise the country table (pages 30 to 33) is used. The 40% cutoff was chosen to roughly match the English rule: several countries rated "high" in the EF index have only about a fifth to a third of people able to hold a conversation in English (Special Eurobarometer 540, 2024), and the OIF definition of a francophone is looser than that. No other country is marked, even where French is an official language (for example Madagascar, Chad or Niger).

Russian follows the same 40% rule: it glows where at least 40% of people speak it as a first or second language. That covers Russia's ethnic republics (99.4% of Russia's residents speak Russian, 2021 census), Georgia (87%, 2019), Kazakhstan (84%, 2021), Latvia (76%, 2024), Ukraine (68%, 2006), Lithuania (67%, 2021), Estonia (67%, 2021), Armenia (65%, 2022) and Kyrgyzstan (50%, 2022). Belarus already has Russian as its main language. Moldova is kept because Russian is widely understood there, although its 2024 census measured only mother tongue (12%) and usual language (15%), not ability; in Gagauzia a 2023 survey found 96% speak Russian fluently. Uzbekistan (19%, 2025), Tajikistan (26%, 2010), Turkmenistan (19%, 2022) and Azerbaijan (7%, 2019) fall below 40% and are not marked. Figures are from national censuses and surveys as compiled by Wikipedia (Geographical distribution of Russian speakers), and the measures differ somewhat by country.

Portuguese follows the 40% rule: it glows in Mozambique (47% of people aged 5 and over speak it, 2017 census; provincial figures were not available, so the whole country is marked) and Cape Verde (no direct count, but schooling and media are in Portuguese and adult literacy is about 87%). Angola already has Portuguese as its main language. Guinea-Bissau (32%, 2009 census, where Kriol is the shared language) and Timor-Leste (where only 15 to 24 year olds pass 40%, at 50% in 2015, and Tetum is the shared language) are not marked.

Swahili glows across Kenya and Uganda, where it is an official language and the common trade language of the East African Community. It is already the main language in Tanzania. Rwanda and Burundi are not marked: Swahili is official there but used mainly in cities and trade, likely well below 40%.

Turkish is not marked as a lingua franca in Azerbaijan or northwestern Iran: Turkish and Azerbaijani are close enough to understand each other, but people there do not learn Turkish as a shared language. Malay is not marked in Singapore, where English is the shared language.

Amharic glows in the Ethiopian regions where it is the working language of the regional government and schools but not already the main language: the Southern Nations, Nationalities and Peoples region, Gambela, Benishangul-Gumuz and Dire Dawa. Ethiopia's census has no recent second-language counts by region, so the regional working language is used as the stand-in, as literacy is for Arabic. Oromia, Tigray, Afar, Somali and Harari, which work in Oromo, Tigrinya, Afar and Somali, are not marked. Nationally, Amharic is the main language of 29% of Ethiopians (2007 census).

Spanish glows across all of Belize, where roughly half the population speaks it alongside English and Kriol.

Danish is not marked in Greenland: it is widely used in government, education and business, but most Greenlanders speak only Greenlandic, so it is unlikely to reach 40%.

Modern Standard Arabic follows the 40% rule using adult literacy as a stand-in, since nobody speaks it as a first language and it is learned at school. It glows in every Arab League member on the map (literacy from 50% in Iraq and 54% in Mauritania up to 98% in Jordan; UNESCO figures, 2015 to 2018), plus Western Sahara with Morocco, so it also covers the Berber regions of Morocco and Algeria, where schooling is in Arabic. In Iraq it does not glow in the three Kurdistan Region provinces (Dihok, Arbil and As-Sulaymaniyah), where schooling has been in Kurdish since the 1990s; Kirkuk (At-Ta'mim) and Syria's Hasaka are kept. Chad is not marked (literacy 22%), so its Chadian Arabic regions do not get the MSA tint. The Arabic-majority region of northern Israel (HaZafon) is marked, as Arab citizens are schooled in Arabic. Somalia, Djibouti and Somaliland are left out, because Arabic is not widely used there as a common language.

### Projected lingua francas for 2050

Rows with `year` = 2050 mark countries where a language is not yet a lingua franca because schooling has not reached enough people, but where it is the language of school and official life and is likely to pass the threshold as schooling spreads. They are not used for structural cases, where a government or society has chosen another language. Only English, French and Portuguese are projected; Russian is falling in most former Soviet states by choice, and Hindi, Swahili and Arabic have no clear capacity-limited cases.

- **French:** the OIF's 2026 report includes a scenario in which better schooling raises francophone rates in sub-Saharan Africa by 50% by 2050. Applied to today's rates, it lifts Guinea (28% to about 42%) and Madagascar (39% under method 2, to about 59%) past 40%. The Central African Republic (24%) only passes under the report's stronger 75% scenario and is not marked. Mali, Burkina Faso and Niger are not projected to gain: their governments demoted French to a working language in 2023 to 2025. Equatorial Guinea (Spanish already the shared language) and Mauritania (Arabic) are also left out.
- **Portuguese:** Timor-Leste, where 50% of 15 to 24 year olds already spoke, read and wrote Portuguese in 2015 (up from 17% in 2004), so the adult share rises as those cohorts age; and Guinea-Bissau, where Portuguese speakers rose from 11% (1979) to 32% (2009).
- **English:** countries where English is the official language and the medium of instruction from early or mid primary school onward, but that the EF index does not yet rate "high": Uganda, Zambia, Malawi, Botswana, Namibia, Sierra Leone, Liberia, The Gambia, Eswatini, Lesotho and Rwanda (which moved its schools to English in 2008, and to English from Primary 1 in 2020). Malawi is the weakest of these: English has been the medium from Standard 1 by law since 2014, but teachers often teach in Chichewa and fewer than half of pupils finished primary school in 2014. In the Western Balkans, Montenegro is projected: in the 2023 census 38% of people aged 15 and over knew English, up from 26% in 2011, so on that trend it passes 40% within a few years. North Macedonia and Kosovo are not projected, since neither has published a count of English speakers. Albania and Bosnia and Herzegovina are not projected: in their latest adult education surveys (2016 and 2017) only about 40% of adults aged 25 to 64 knew any foreign language, and English was only part of that (in Albania, English was 40% of the foreign languages known). Serbia is marked through the EF index, and Croatia through the EU projection above. In South Asia the test is whether most children are now schooled in English, since people schooled from about 2010 to 2035 will be most of the adults in 2050. Nepal is projected: since 2007 public schools may choose English as the medium of instruction, many have switched to keep pupils from leaving for private English schools, and it has South Asia's highest EF score (518 in 2026). In India, the southern states are projected: Kerala and Lakshadweep, Tamil Nadu, Puducherry, Andhra Pradesh (which on this map still includes Telangana) and Karnataka. In 2011 between 12% and 28% of people there spoke English, but by 2019-20 most pupils were in English-medium schools in each of them except Karnataka (about 47%, and rising): about 74% in Telangana, 65% in Kerala and 58% in Tamil Nadu, and Andhra Pradesh moved all government schools to English in 2020. Elsewhere in India the same test adds Jammu and Kashmir (close to all pupils in English-medium schools), Delhi (about 60%), Punjab (51%), Haryana (about 51%, up from 28% in 2014-15) and Himachal Pradesh (which is moving all government schools to English from Class I), and the northeastern states where English is an official language and the usual school language: Arunachal Pradesh, Nagaland, Meghalaya, Mizoram, Manipur and Sikkim. The rest of the Hindi belt, Gujarat, Maharashtra, West Bengal, Odisha, Assam and Tripura are not projected, because most pupils there are still taught in Hindi or the state language. Pakistan as a whole is left out, though not because it has chosen Urdu: policy has swung both ways (Punjab moved government primary schools to English in 2009 and back to Urdu in 2019, while its exam boards began moving secondary exams to English in 2025). It is left out because too few pupils get real English-medium schooling: about 37% attend private schools (2019), which are English-medium in name but often teach in Urdu, and literacy has stayed near 60% since 2014-15. Islamabad Capital Territory is the exception and is projected: literacy is 84% (2023 census), and the roughly 200,000 pupils in its government schools are only about a third of the territory's pupils, so most attend private, mostly English-medium schools. Bangladesh is left out because almost everyone shares Bengali and schools teach in it. Tanzania is left out because primary school is taught in Swahili. In the EU, the 2050 projection ages the 2024 survey's age groups: by 2050 about 58% of adults will be people now under 35 (counted at today's 15 to 34 rate, which is conservative because teenagers today do at least as well), about 29% people now 35 to 54, and about 13% people now 55 and over. On that estimate Austria and Greece (about 50%), Latvia and Lithuania (about 50%), Croatia (48%), Slovakia and Czechia (44%), Portugal (43%) and Italy (43%) pass 40% by 2050; for example 55% of Italians aged 15 to 34 can hold a conversation in English, against 32% of those aged 35 to 54 and 11% of those 55 and over. Spain (36%), Bulgaria (35%), Poland (33%), France (32%), Hungary (27%) and Romania (24%) do not. The United Arab Emirates is projected on the schooling test: about three quarters of pupils attend private schools, most of them English-medium, and government schools teach maths and science in English; there is no direct count of adult English speakers today. Ukraine, Georgia, Moldova, Kazakhstan, Chile, Uruguay, Costa Rica, South Korea and Vietnam are not projected: English is growing among the young in each, but the available surveys put even young adults below what would be needed by 2050. Sri Lanka is left out: only about 3.5% of government school pupils were taught in English in 2024, and the rest in Sinhala or Tamil. In Southeast Asia, Malaysia and the Philippines are already marked and Singapore has English as its main language. Indonesia, Thailand, Vietnam, Cambodia, Laos, Myanmar and Timor-Leste teach in their national languages and are not projected. Vietnam is the one to watch: a 2025 plan makes English compulsory from grade 1 by 2030 and aims to train 200,000 teachers to teach their subjects in English by 2035, but pupils schooled under it will still be a minority of adults in 2050.

The reverse is also projected: rows with `year` = -2050 are lingua francas that governments or younger generations are choosing to drop, so they are shown today but not on the 2050 map.

- **French:** Mali and Burkina Faso, which demoted French to a working language in 2023 in favour of national languages and have left the OIF; and Algeria, which has long promoted Arabic over French and in 2022 began teaching English in primary school. Morocco, Tunisia, Senegal and Haiti keep French, since it remains the language of higher education and business there.
- **Russian:** Ukraine, Lithuania, Georgia and Moldova, where schools and younger people have turned to the national language and English, so the share who speak Russian falls as older generations age. Latvia and Estonia keep Russian because of their large native Russian-speaking communities, and Kazakhstan, Kyrgyzstan and Armenia because Russian remains a language of schooling, work and migration there.

These projections change the 2050 map and 2050 lingua franca GDP and area only. The 2050 speaker estimates in `speakers_by_year.csv` do not include them.

## population_by_year.csv

UN World Population Prospects 2024 country populations, used for the year switch. Estimates for 1980 and 2000; medium-variant projections for 2026 and 2050.

| column | meaning |
|---|---|
| `iso3` | Country code. |
| `year` | 1980, 2000, 2026 or 2050. |
| `population_thousands` | Population in thousands. |
| `source` | Where the figure comes from. Somaliland uses Somalia's figures, since the UN does not report it separately; only the growth ratios are used. |

**How heights change by year:** each region's current density is multiplied by its country's population ratio (population in the chosen year / population in 2026), so a country's regional pattern stays as it is today and only its overall level moves. The height scale is fixed at the current map's scale for every year, so 1980 reads lower and 2050 taller. Regions are not re-drawn for past borders.

## speakers_by_year.csv

Native and total speaker estimates for 1980, 2000 and 2050, shown in tooltips and in the selection totals when a year is picked. "Current" figures still come from `languages.csv`.

| column | meaning |
|---|---|
| `language` | Must match `languages.csv` (merged names, for example `Hindustani`). |
| `year` | 1980, 2000 or 2050. |
| `native_millions`, `total_millions` | Estimates, rounded to three significant figures. |
| `method` | `census`: anchored to census language shares; `scaled`: scaled by UN population change only. |
| `source` | Plain-language description of how the row was produced. |

This file is generated by `tools/build_speakers_by_year.js`; re-run it after changing current speaker counts, regions, second-language zones, or the census anchors. The method:

- **Native speakers:** the current figure is multiplied by a growth factor. The factor averages each country's growth, weighted by where the language's speakers live today. Population growth comes from the UN figures above. For India, Pakistan and China, it also uses the change in the language's share of the population between censuses (`tools/census_anchors.csv`): India 1991, 2001 and 2011; Pakistan 1981, 1998 and 2023; China 1990, 2000 and 2020 (ethnic group counts as a proxy for Zhuang, Uyghur and Tibetan). 1980 uses the nearest available census (India 1991, China 1990). 2050 uses population change only.
- **Total speakers:** native estimate plus the current second-language speakers scaled by population change in the language's second-language zones. This does not capture changes in how widely a language is learned (for example the growth of English as a second language since 1980), so totals for global lingua francas are conservative.
- Published counts from different sources and editions (Ethnologue editions, censuses) define languages differently, so they are used as growth anchors rather than copied in directly. Copying them would create artificial jumps between years.

To regenerate (needs Node.js):

```
cd tools && npm install && cd ..
node tools/build_speakers_by_year.js
```

## gdp_by_year.csv

Country GDP for each year the map shows. One row per country and year.

| column | meaning |
|---|---|
| `iso3` | Country code from `countries.csv`. |
| `year` | 1980, 2000, 2026 (used for "Current") or 2050. |
| `gdp_billion_usd` | GDP in billions of US dollars at purchasing power parity, constant 2017 prices, so every year is on the same scale. |
| `source` | Where the figure comes from and how any gap was filled. |

Sources and method:

- **Main series:** OECD ENV-Growth 2025, published in the IIASA Shared Socioeconomic Pathways (SSP) database v3.2. It gives historical estimates to 2025 and projections after that.
- **2026:** the 2025 estimate moved forward one year at the SSP2 growth rate for 2025 to 2030.
- **2050:** the SSP2 ("middle of the road") projection.
- **Gaps in 1980 and 2000** (mostly former Soviet, Yugoslav and Czechoslovak states, plus a few countries whose series start later): the earliest OECD value is carried back with Maddison Project Database 2023 real GDP growth. Where Maddison has no data, GDP per person is held constant and scaled by IIASA population.
- **Somaliland:** the sources report Somalia as a whole, so Somalia's GDP is split between the two by current population.
- **Greenland** has no figure in these sources and is left out of the GDP sums.

**Regional GDP** is not stored. The page splits each country's GDP among its regions by population (`regions.csv`), using the same regional pattern for every year.

**GDP view.** The **Height** switch can show GDP per km² instead of people per km². GDP density is the region's GDP divided by its area. Heights use a fixed scale set by today's values (the 97th-percentile region is the tallest), so switching years shows GDP growing or shrinking on the same scale, as the population view does.

**Language GDP** in the selection panel and tooltips:

- **Plurality-region GDP:** GDP of the regions where a selected language is the plurality language.
- **Lingua franca GDP:** GDP of every region where a selected language is either the plurality language or a second language (`second_language.csv`, plus every Arabic-dialect region for Modern Standard Arabic). It includes the plurality regions, so it is always at least as large as plurality-region GDP.

Each region is counted once in each figure, however many selected languages it has. Shares are out of the world total in `world_by_year.csv`. Native and total speakers are also shown as shares of world population.

**Language area** works the same way: **plurality-region area** is the land area of the regions where a selected language is the plurality language, and **lingua franca area** adds every region where it is a second language. Areas are measured from the map shapes, so no file stores them. Shares are out of the total area of all mapped regions (Antarctica is not mapped), and they are the same in every year.

## world_by_year.csv

The denominators for the shares shown in the selection panel.

| column | meaning |
|---|---|
| `year` | 1980, 2000, 2026, 2050. |
| `population_thousands` | World population, UN World Population Prospects 2024 (medium variant for 2026 and 2050). |
| `gdp_billion_usd` | World GDP: the sum of every economy in the GDP series, including ones not drawn on the map. Same units as `gdp_by_year.csv`. |

The share of total speakers can be overstated, because people who speak several languages are counted once for each language.

## tools/census_anchors.csv

The census language shares used above. One row per language, country and census.

| column | meaning |
|---|---|
| `language` | Map language (for example `Hindustani` = census Hindi + Urdu). |
| `iso3` | Country of the census. |
| `census_year` | Census year. |
| `used_for` | Which map year the census stands for: `1980`, `2000` or `current`. A language needs a `current` row for a country before its other rows are used. |
| `speakers`, `population_base` | Speaker count and the population it is a share of. |
| `share_percent` | Used instead when the census reports a percentage. |
| `source`, `note` | Citation and caveats. |

## Testing locally

Browsers block data files on pages opened straight from disk. From the folder that holds `index.html`, run

```
python3 -m http.server
```

and open http://localhost:8000.
