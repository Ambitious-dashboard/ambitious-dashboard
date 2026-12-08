# Glossary <a id="glossaire"></a>

This glossary explains the product and sim racing words, with their French equivalent, and a few technical terms. It is the only chapter of the manual where jargon is used without detour. The other chapters point here.

## Product terms <a id="glossaire-produit"></a>

- **Accent** (French: *Accent*): one of the seven colour roles of the Studio; it colours the outline of tiles and panels.
- **Assignment to the device** (French: *affectation à l'appareil*): choosing, in SimHub, the dashboard to show on your screen or wheel. It must be redone after a dashboard update, because the folder name carries the version number.
- **Drawn preview** (French: *aperçu dessiné*): the image of a dashboard screen that the Studio draws with sample values. It is not a capture from the wheel.
- **Update assistant** (French: *assistant de mise à jour*): the small program shipped with the plugin that replaces the plugin files during an update, keeps a safety copy and puts the old version back if the new one does not start.
- **Test bench** (French: *banc d'essai*): the program that shows the plugin interface outside SimHub, with sample data. The screenshots in this manual come from it.
- **Draft** (French: *brouillon*): the safety copy of your unsaved Studio changes, offered when you reopen.
- **Channel** (French: *canal*): Stable or Beta. Beta pre-releases are downloaded by hand from the releases page.
- **Embedded catalogue** (French: *catalogue embarqué*): the list of cars known to the plugin, shipped with it. It only holds one measured car to date.
- **Dashboard** (French: *dashboard*): the 850 × 480 pixel display meant for your screen or wheel, installed in SimHub.
- **DashTemplates**: the SimHub folder where installed dashboards are stored.
- **Dash Studio**: the dashboard editor built into SimHub. Not to be confused with the plugin's Studio.
- **Dependency** (French: *dépendance*): another plugin that Ambitious Dashboard needs; here, NeoRed.
- **Master screen** (French: *écran maître*): the main screen that a long press can return to (Race by default).
- **Fixed element** (French: *élément fixe*): a dashboard element with no setting in the Studio ("Not adjustable").
- **Frame** (French: *encadré*): a frame of the dashboard whose colour, and sometimes visibility, can be set.
- **NeoRed**: the SimHub plugin, the work of Haagel, that supplies Le Mans Ultimate data to the dashboard.
- **Global profile / car profile** (French: *profil global / profil de voiture*): the global profile applies to every car; a car profile only keeps the settings of its own car, the rest follows the global one.
- **Matching rule** (French: *règle d'association*): a rule on the Vehicle page that links a car (by name or class) to a profile. The first matching rule wins.
- **Role** (French: *rôle*): a family of elements that share a colour in the Studio (main colour, secondary colour, accent, tile background, text, secondary text).
- **Rotation** (French: *rotation*): the set of main screens that the buttons cycle through (Race and Relative).
- **Checksum** (French: *somme de contrôle*, SHA-256): a fingerprint computed on a file. It is used to check that a download is intact. It does not prove who published it.
- **Value source** (French: *source de la valeur*): the data a tile or a value shows, chosen from a compatible list.
- **Local test source** (French: *source locale de test*): a mode reserved for tests, where updates come from a folder on the PC and not from GitHub. A banner flags it.
- **Studio**: the plugin tab where the look of the dashboard is set.
- **Theme** (French: *thème*): a set of colours applied at once: A5 original, Night endurance, High contrast, Graphite.
- **Tile** (French: *tuile*): a dashboard block that shows a value with a title (for example traction control).
- **Veil** (French: *voile*): the semi-transparent dark layer placed under some elements; it is set under "Advanced".

## Sim racing terms <a id="glossaire-sim"></a>

- **BB** (brake bias; French: *répartition de freinage*): the split of braking force between front and rear, adjustable in the cockpit.
- **Lap review** (French: *bilan du tour*): the screen that sums up the lap that has just been completed.
- **Engine map, MAP** (French: *cartographie moteur*): the engine operating mode chosen in the cockpit.
- **Delta** (French: *écart*): the time gap to a reference, for example your best lap.
- **Flags** (French: *drapeaux*): the track signals: blue, yellow, red, green, chequered, and the full course yellow (French: *neutralisation de la course*).
- **Hybrid** (French: *hybride*): a car with an electric motor and a battery, in addition to the combustion engine.
- **Hypercar, LMP2, LMGT3**: the car classes of Le Mans Ultimate. The plugin recognises the class to choose a profile; this recognition is to be proven in acceptance testing.
- **Le Mans Ultimate, LMU**: the game the dashboard is designed for.
- **Lift and coast** (French: *lever de pied*): lifting off the throttle before braking to save fuel or energy. An alert screen carries this name.
- **Pit limiter** (French: *limiteur de vitesse aux stands*): the device that caps speed in the pit lane.
- **REGEN** (regeneration; French: *régénération*): energy recovery under braking on a hybrid car.
- **Relative** (French: *Relatif*): the screen that shows the cars close to yours and their gaps.
- **TC** (traction control; French: *antipatinage*): the device that limits drive wheel spin. **TC CUT**: the traction control cut.
- **Estimated lap** (French: *tour estimé*): the lap time predicted from the lap in progress.

## Technical terms <a id="glossaire-technique"></a>

- **JSON file** (French: *fichier JSON*): a structured text file. Exported profiles (`.ambitious-profile.json`) and rule lists (`.ambitious-rules.json`) are such files.
- **NCalc formula** (French: *formule NCalc*): the formula language of SimHub dashboards, which reads properties to show values.
- **Hexadecimal, #RRGGBB** (French: *hexadécimal*): the way to write a colour with six digits or letters (0 to 9 and A to F): red, green, blue. With eight characters, #AARRGGBB, the first two give the transparency.
- **Log** (French: *journal*): the file where the plugin notes what happens, under `logs\` in the data folder.
- **Property** (French: *propriété*): a value the plugin publishes in SimHub so that the dashboard can read it.
- **Administrator rights, elevation** (French: *droits d'administrateur, élévation*): the permission Windows asks for to write in a protected folder.
- **Release** (French: *version publiée*): a version of the plugin put online on the public repository, with its files and its checksum.
- **Ticket** (French: *ticket*, GitHub issue): a message opened on the public repository to report a problem.
- **Pull request**: a proposal to change the code. It is not possible here: the code is not public.
