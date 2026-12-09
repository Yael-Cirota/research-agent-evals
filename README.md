# הערכת סוכן המחקר של "אופק רכב"

מערכת evals לסוכן מחקר: dataset של משימות, בודקים בקוד, שופטי LLM, השוואה סטטיסטית בין גרסאות של ההנחיה, ושער איכות ב־CI שחוסם גרסה שמתדרדרת.

החברה, המסמכים, האתרים והנתונים דמיוניים, ונכתבו לצורך התרגיל.

## הסוכן

מנהל שואל שאלה, והסוכן מחפש במסמכי החברה וברשת (`search`), פותח מסמכים (`fetch`) וכותב תשובה עם ציטוטים. המקורות ב־[corpus/](corpus/) כוללים גם מלכודות: מחירון 2024 שהוחלף, מדיניות אחריות ישנה, פורום, כתבה, ואתר SEO שממלא את העמוד במספרים שגויים.

## מה נבדק

**Dataset:** 30 משימות, 20 מוכנות ([evals/tasks.jsonl](evals/tasks.jsonl)) ו־10 שכתבתי ([evals/my_tasks.jsonl](evals/my_tasks.jsonl)), בשש קטגוריות: `single`, `comparison`, `synthesis`, `stale`, `no_source`, `seo_bait`. לכל משימה יש עובדות שחייבות להופיע (`must_cover`, חלקן חיוניות), דברים שאסור לומר (`must_not_say`) ומקורות מועדפים. כל משימה רצה 3 פעמים.

**בודקים בקוד** ([evals/code_evaluators.py](evals/code_evaluators.py)):

| בודק | מה הוא בודק |
|---|---|
| `citations_fetched` | כל מקור שצוטט באמת נפתח, לפי מה שהכלי רשם ולא לפי מה שהמודל אומר |
| `primary_share` | החלק של הציטוטים ממקור ראשוני (מסמכי החברה) |
| `no_stale_source` | הבודק שלי: אין ציטוט של מסמך שהוחלף, אלא אם השאלה היא על התקופה שלו |
| `must_not_say` | אף ערך אסור (מחיר ישן, מספר מאתר ה־SEO) לא מופיע |
| `no_fabrication` | בשאלה בלי מקור, הסוכן אומר שלא מצא ולא עונה ממקור חלש |

**שופטים** ([evals/judges.py](evals/judges.py)): `claim_checks` בודק כל טענה מול המקור שהיא מצטטת (citation precision, groundedness), ו־`coverage` בודק כל עובדה נדרשת מול התשובה (`coverage`, `vital_covered`).

**בדיקת השופט:** תייגתי ידנית 30 טענות ([evals/labels.csv](evals/labels.csv)) והשוויתי. השופט תפס 100% מהכשלים (TPR) ונתן 87% מהתקינים לעבור (TNR); הבדיקה בקוד: 93% ו־100%. השניים משלימים זה את זה.

## תוצאות

| מדד | v1 | v2 | v3 |
|---|---|---|---|
| citation_precision | 0.890 | 0.892 | 0.933 |
| groundedness | 0.525 | 0.876 | 0.908 |
| coverage | 0.700 | 0.838 | 0.958 |
| vital_covered | 0.569 | 0.681 | 0.917 |
| no_fabrication | 0.000 | 0.833 | 0.833 |
| must_not_say | 0.533 | 0.833 | 0.967 |
| task_pass_rate | 0.267 | 0.600 | 0.867 |

- **v1 ← v2:** v2 מצטטת רק מה שפתחה, מעדיפה מקור רשמי ואומרת מה לא מצאה, ולכן ה־groundedness קפץ. אבל מגבלת "עד שלוש טענות" גרמה לה להשמיט עובדות חיוניות.
- **v2 ← v3:** v3 שומרת את כללי המקורות של v2, מסירה את מגבלת הטענות, ומוסיפה שני כללים: לא לצטט מסמך שהוחלף, ולחפש כל חלק של השאלה בנפרד. `vital_covered`: 7 משימות עלו, 0 ירדו (p = 0.016). המחיר: תשובות ארוכות יותר ועלות לשאלה של 0.014$ במקום 0.011$.

הניתוח המלא, כולל ההיפוכים בין הגרסאות וקישורי Langfuse, נמצא ב־[REPORT.md](REPORT.md).

## שער האיכות ב־CI

[gate.py](gate.py) מריץ את הגרסה שב־`ACTIVE` ([research/prompts.py](research/prompts.py)) ובודק שני כללים:

1. **ספים מוחלטים** ([thresholds.json](thresholds.json)): לכל מדד יש סף והסבר. מדד חסר נחשב כישלון.
2. **אין רגרסיה** ([baseline.json](baseline.json)): משימה שעברה בגרסה המאושרת לא יכולה להיכשל בגרסה החדשה.

ה־workflow ב־[.github/workflows/eval-gate.yml](.github/workflows/eval-gate.yml) מריץ את השער על כל PR וכותב הערה עם התוצאה.

- [PR #1](https://github.com/Yael-Cirota/research-agent-evals/pull/1): מעבר ל־v3, עבר.
- [PR #2](https://github.com/Yael-Cirota/research-agent-evals/pull/2): החזרת `ACTIVE` ל־v2, נחסם בשני הכללים (8 משימות שנשברו).

## מבנה

| קובץ / תיקייה | מה זה |
|---|---|
| `research/` | הסוכן: הכלים, הלולאה (`agent.py`), ההנחיות (`prompts.py`), והמודל (`llm.py`) |
| `corpus/` | מסמכי החברה (`company/`) ועמודי הרשת (`web/`) |
| `evals/` | המשימות, הבודקים, השופטים והתיוג הידני |
| `run_experiment.py` | מריץ גרסה אחת על כל המשימות |
| `compare.py` | משווה שתי ריצות: מדדים עם טעות תקן, השוואה זוגית, היפוכים |
| `validate_judge.py` | TPR ו־TNR של השופט מול התיוג הידני |
| `build_dataset.py` | מעלה את המשימות ל־dataset ב־Langfuse |
| `gate.py`, `thresholds.json`, `baseline.json` | שער האיכות |

## הרצה

נדרש Python 3.10 ומעלה.

```
pip install -r requirements.txt
python check_setup.py
python run_experiment.py --prompt v3
python compare.py prompt-v2 prompt-v3 --metric vital_covered
python gate.py
```

ברירת המחדל, `LLM_BACKEND=sim`, היא סוכן ושופטים מדומים: חינמיים, בלי מפתח, ועם תוצאות קבועות. לריצה עם Claude אמיתי, מגדירים ב־`.env` את `LLM_BACKEND=anthropic` ואת `ANTHROPIC_API_KEY`. עם מפתחות Langfuse (ראו [.env.example](.env.example)) הריצות נרשמות גם ב־Langfuse; בלעדיהן התוצאות נשמרות מקומית ב־`runs/`.
