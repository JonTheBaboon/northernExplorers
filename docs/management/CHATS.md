# Starta ett ämnessamtal

Använd samma projekt och en revision som innehåller projektgrunden. Börja med följande text och lägg till en rad från tabellen.

> Läs AGENTS.md och docs/management/PROJECT_STATUS.md. Följ länkarna för ditt område. Svara på svenska. Håll idéer och godkända beslut åtskilda. Utgå från att du saknar tidigare chattar.

| Chatt | Startmeddelande |
| --- | --- |
| Project Management & AI Strategy | Använd $project-manager för att sammanfatta läget, beroenden och nästa uppgift. |
| Game Vision | Låt mig berätta min spelidé fritt. Fråga först vilken stund i spelet jag ser framför mig. Vänta med egna förslag. |
| Game Design | Använd $game-designer för att pröva ett spelarval och hur det kan testas. |
| World Building | Hjälp mig utforska världen och markera vilka delar av historien som är förslag. |
| Art Direction | Hjälp mig beskriva hur bild och ljud ska stödja spelarupplevelsen. |
| Architecture | Använd $game-architect för att identifiera vilka krav vi behöver innan vi väljer teknik. |
| Development | Läs den aktuella uppgiften och identifiera godkänd omfattning samt hur ändringen ska testas. |
| QA & Testing | Använd $code-reviewer för en konkret ändring. Ange hur ett eventuellt fel kan återskapas. |
| AI & Agent Management | Granska vilka återkommande arbetsmoment som motiverar en ny skill. |

När vi har en konkret idé kan vi fråga ”Använd $vision-reviewer för att granska idén mot godkända principer”.

## Byta AI-verktyg

Dela README.md, AGENTS.md, docs/ och .agents/skills/ från samma revision. Kontrollera att den dolda katalogen följer med och att innehållet får delas. Utelämna lokala inställningar och hemligheter.

Om verktyget saknar stöd för $-kommandon, bifoga motsvarande SKILL.md och be verktyget följa den. Bifoga även relevanta dokument om verktyget saknar filåtkomst. Testa genom att be verktyget ange nuvarande fas, ett beslutat arbetssätt och ett öppet teknikval med filhänvisningar.
