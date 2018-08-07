# MODS-Only Items

This applies to the following PUDL projects:

 * `pudl0004`
 * `pudl0009`
 * `pudl0017`
 * `pudl0036`
 * `pudl0038`
 * `pudl0044`
 * `pudl0077`
 * `pudl0090`
 * `pudl0100`
 * `pudl0115`
 * `pudl0116`
 * `pudl0120`
 * `pudl0124`
 * `pudl0125`
 * `pudl0137`

A few of these projects have objects that have catalog records in Voyager and should load just fine (Western Americana, `pudl0017` is the best example of this). The data in this report does not include those (56) items even though their legacy MODS records are included with the METS. The data that follows represents the 17440 items for which we _only have MODS_ (there are 17,496 total objects in the set).

## Element Usage
```xquery
declare namespace mods = 'http://www.loc.gov/mods/v3';
declare namespace mets = 'http://www.loc.gov/METS/';

declare variable $mods := collection('/db/pudl/pudl_compiled/')//mets:mets[not(.//mets:mdRef)]//mods:mods;

declare function local:list_child_element_names($e) {
    for $name as xs:string in distinct-values($e/*/local-name())
    order by $name
    return $name
};

declare function local:list_all_elements($e as element()*, $indent as xs:string) {
    (: Whitespace is a pain in the neck. Call with something like 
          local:list_all_elements($mods, "+")
       and then format in another editor
    :)
    for $element-name in local:list_child_element_names($e)
    return if ($element-name eq "") then ()
        else
            let $query as xs:string := concat('$mods//mods:', $element-name),
                $child-elements as element()* := util:eval($query),
                $report :=  concat($indent, $element-name)
            return if (empty($child-elements)) then 
                $report
            else
                ($report, local:list_all_elements($child-elements, concat($indent, "--")))
};

local:list_all_elements($mods, "+")
```
```
abstract
accessCondition
genre
identifier
language
--languageTerm // 3 values: "eng", "ara", "rus"
location
--holdingSimple
----copyInformation
------shelfLocator
------subLocation
--physicalLocation
--url
name
--namePart
--role
----roleTerm
note
originInfo
--copyrightDate
--dateCreated
--dateIssued
--dateOther
--issuance
--place
----placeTerm
--publisher
physicalDescription
--extent
recordInfo
--languageOfCataloging
----languageTerm
--recordChangeDate
--recordContentSource
--recordCreationDate
--recordIdentifier
--recordOrigin
relatedItem
--location
----holdingSimple
------copyInformation
--------shelfLocator
--------subLocation
----physicalLocation
----url
--note
--titleInfo
----nonSort
----nonsort
----partName
----partNumber
----subTitle
----subtitle
----title
--typeOfResource
subject
--cartographics
----coordinates
--genre
--geographic
--name
----namePart
----role
------roleTerm
--temporal
--topic
tableOfContents
titleInfo
--nonSort
--nonsort
--partName
--partNumber
--subTitle
--subtitle
--title
typeOfResource
```

## Subjects
These are all of the subjects in the set, after space is normalized. There are still some problems related to whitespace and minor inconsistencies, e.g.:

```
Class of 1877 Boathouse (Princeton, N.J.)
Class of 1887 Boat House (Princeton, N.J.)
Class of 1887 Boathouse (Princeton, N. J.)
Class of 1887 Boathouse (Princeton, N.J.)
```

### All Subjects
```xquery
let $subjects :=
    for $s in $mods//mods:subject/string()
    let $n := normalize-space($s)
    return $n
for $s in distinct-values($subjects)
order by $s
return $s
```

```
101 Ranch Historic District (Okla.)
1879 Hall (Princeton, N.J.)
1901 Hall (Princeton, N.J.)
1903 Hall (Princeton, N.J.)
1903 Hall (Princeton. N.J.)
1915 Hall (Princeton, N.J.)
1922 Hall (Princeton, N.J.)
1927 Hall (Princeton, N.J.)
1937 Hall (Princeton, N.J.)
1938 Hall (Princeton, N.J.)
1939 Hall (Princeton, N.J.)
1940 Hall (Princeton, N.J.)
1942 Hall (Princeton, N.J.)
40.340576/-74.664655
40.342869/-74.657848
40.343413/-74.6488
40.3443/-74.648473
40.344653/-74.659248
40.344719/-74.656574
40.344719/-74.65694
40.3449/-74.653893
40.34491/-74.656064
40.34495/-74.651918
40.345046/-74.655429
40.345082/-74.656744
40.345263/-74.657423
40.345328/-74.656541
40.345359/-74.659666
40.345394/-74.655357
40.34555/-74.656933
40.345591/-74.658685
40.345797/-74.65456
40.345827/-74.656613
40.345827/-74.660627
40.345863/-74.656253
40.345943/-74.657482
40.346029/-74.657136
40.346321/-74.660941
40.346367/-74.657862
40.346367/-74.660307
40.346412/-74.655946
40.346679/-74.659941
40.34673/-74.655259
40.346755/-74.661307
40.34714524/-74.65927882
40.347274/-74.658045
40.34745173/-74.66012844
40.347546/-74.654514
40.34766935/-74.6591313
40.347803/-74.662118
40.34781552/-74.65862657
40.347964/-74.657868
40.34811/-74.66219
40.348307/-74.656521
40.348373/-74.654762
40.348433/-74.66236
40.348599/-74.661556
40.34864/-74.659359
40.34871282/-74.66001781
40.348866/-74.656214
40.348902/-74.654377
40.349043/-74.6586
40.349053/-74.664249
40.34907855/-74.66020631
40.349381/-74.65896
40.349486/-74.650428
40.349789/-74.656103
Aaron Burr Hall (Princeton, N.J.)
Abajo Mountains (Utah)
Abiquiu (N.M.)
Acambaro (Guanajuato, Mexico)
Acanceh (Mexico)
Acapulco (Mexico)
Acoma (N.M.)
Acoma Indians
Advertising
Aerial level views
Aerial views
African Americans
Agriculture
Aguascalientes (Mexico)
Ahwahnee Hotel
Alameda County (Calif.)
Alaska
Albany (N.Y.)
Albany County (Wyo.)
Alberta
Albuquerque (N.M.)
Alexander Hall (Princeton, N.J.)
Algonquian Indians
Alleghany HYP Club (Pittsburgh, Pa.)
Alpine County (Calif.)
Alviso (Calif.)
Amatlan (Morelos, Mexico)
Amecameca (Mexico)
American Fork Canyon (Utah)
American Horse, Dakota Chief
Amusements
Anadarko (Okla.)
Animals
Animas River (Colo. and N.M.)
Antigua (Guatemala)
Antiquities
Antlers Hotel (Colo.)
Apache Canon (N.M.)
Apache Indians
Arapaho Indians
Architecture
Arikara Indians
Arizona
Arizpe (Sonora, Mexico)
Armour Packing Company
Arny, W. F. M. (William Frederick Milton)
Art
Art Museum (Princeton, N.J.)
Artesian (S.D.)
Arthur, Chester Alan
Aspen (Colo.)
Aspen (Wyo.)
Assimilation (Sociology)
Astor, John Jacob
Astoria (Or.)
Asylum for the Insane of the State of California
Atchison, Topeka, and Santa Fe Railroad Company
Athletic Club (Princeton, N.J.)
Atlantic and Pacific Railroad Company
Atsina Indians
Aurora (Colo.)
Ayutla (Jalisco, Mexico)
Aztec (N.M.)
Aztec Ruins National Monument (N.M.)
Aztecs
Bacadehuachi (Mexico)
Badlands (S.D. and Neb.)
Baker Memorial Rink (Princeton, N.J.)
Baldwin Hotel (San Francisco, Calif.)
Baltimore (Md.)
Bandelier National Monument (N.M.)
Banners New Jersey Princeton
Bannock Indians
Barnum, P. T. (Phineas Taylor)
Barry, D. F. (David Francis)
Basilica de Santa Maria de Guadalupe (Gustavo A. Madero, Mexico)
Battlefields
Bavispe River (Mexico)
Bayard Lane (Princeton, N.J.)
Bayfield (Colo.)
Beaumont (Tex.)
Beaver Creek (Colo.)
Beaver Creek (Nebr.)
Beavers Bend State Park (Okla.)
Beehive House (Salt Lake City, Utah)
Belcher, Jonathan 1682-1757
Belle Fourche (S.D.)
Bendheim Hall (Princeton, N.J.)
Benicia (Calif.)
Berkeley (Calif.)
Berthoud Pass (Colo.)
Bessemer (Colo.)
Big Cottonwood Canyon (Salt Lake County, Utah)
Big Foot
Big Thompson River (Colo.)
Bisbee (Ariz.)
Black Canyon (Ariz. and Nev.)
Black Canyon of the Gunnison (Colo.)
Blackmore, William
Blair Hall (Princeton, N. J.)
Blair Hall (Princeton, N.J.)
Blair Tower (Princeton, N.J.)
Bogy, Lewis V. (Lewis Vital)
Bolivia
Bonampak Site (Mexico)
Bonner-Marquand Gymnasium (Princeton, N.J.)
Bonneville Salt Flats (Utah)
Boothill (Tombstone, Ariz.)
Bora Indians
Borglum, Solon Hannibal
Boston (Mass.)
Boulder (Colo.)
Boulder Canyon (Colo.)
Boulder Creek (Calif.)
Bowen Hall (Princeton, N.J.)
Box Canyon (Ouray County, Colo.)
Bridal Veil Falls (Minn.)
Bridger (Mont.)
Bridges New Jersey Princeton
Brigands and robbers
Brigham City (Utah)
Brighton Reservation (Fla.)
British Columbia
Broadmoor (Hotel : Colorado Springs, Colo.)
Brooklyn (New York, N.Y.)
Brotherton Indians
Brown Hall (Princeton, N.J.)
Brule Indians
Buena Vista, Battle of, Mexico, 1847
Buffalo (N.Y.)
Buffalo Bill
Buffalo Bill's Wild West Company
Buildings
Bunker Hill Monument (Boston, Mass.)
Burr, Aaron 1716-1757
Burr, Aaron 1756-1836 Tomb
Buyers Hall (Princeton, N.J.)
Cabazon (Calif.)
Cache la Poudre River (Colo.)
Caddo Indians
Cajamarquilla Site (Peru)
Calaveras County (Calif.)
Caldwell Field House (Princeton, N.J.)
Calgary (Alta.)
Calgary Stampede
California
California Midwinter International Exposition (1894 : San Francisco, Calif.)
California State Capitol (Sacramento, Calif.)
Calistoga (Calif.)
Camargue (France)
Cameron Cone (Colo.)
Campbell Hall (Princeton, N.J.)
Campeche, Bay of (Mexico)
Campo Indian Reservation (Calif.)
Campo Indians
Campus Club (Princeton, N.J.)
Canada
Cannon Club (N.J.)
Cannon Club (Princeton University)
Cannon Club (Princeton, N.J.)
Cannon Green (Princeton, N.J.)
Canon City (Colo.)
Canon of the Grand (Colo.)
Canon of the Grand River (Colo.)
Canyon Diablo (Ariz.)
Cap and Gown Club (Princeton, N.J.)
Cape Horn (Calif.)
Cape York (Greenland)
Capulin Mountain (N.M.)
Carbonateville (N.M.)
Carmel (Calif.)
Carnegie, Lake (N.J.)
Carpenter Hall (Princeton, N.J.)
Carrier Indians
Carson, Kit
Carthage (Ill.)
Casa Grande (Ariz.)
Cascade Range
Cass Lake (Minn.)
Castillo de Chapultepec (Mexico City, Mexico)
Castillo del Morro (Havana, Cuba)
Castle Crags Wilderness (Calif.)
Castle Gate, The (Utah)
Castle Rock (Colo.)
Cataract Canyon (Ariz.)
Catawba Indian Reservation (S.C.)
Catawba Indians
Catedral (Guatemala, Guatemala)
Catedral Basilica de Nuestra Senora de la Asuncion (Aguascalientes, Mexico)
Catedral Metropolitana Inmaculada Concepcion (Jalapa Enriquez, Mexico)
Catedral de Chihuahua
Catedral de ChihuahuaE
Catedral de Cuernavaca
Catedral de Guadalajara (Mexico)
Catedral de Matamoros
Catedral de Merida (Merida, Mexico)
Catedral de Mexico
Catedral de Monterrey
Catedral de Morelia
Catedral de Puebla
Catedral de San Luis Rey (San Luis Potosi, Mexico)
Catedral de Zacatecas
Cathedral de Culiacan
Cathedral of San Francisco de Asis (Santa Fe, N.M.)
Cathedral of St. John the Divine (New York, N.Y.)
Catholics
Caves
Cemeteries New Jersey Princeton
Central City (Colo.)
Central Pacific Railroad Company
Chaco Canyon (N.M.)
Chadron (Neb.)
Chaffee County (Colo.)
Chamita (N.M.)
Chamula (Mexico)
Chancellor Green (Princeton, N.J.)
Charter Club (Princeton University)
Charter Club (Princeton, N.J.)
Chelly, Canyon de (Ariz.)
Chemawa Indian School
Chemehuevi Indians
Chemical Laboratory (Princeton, N.J.)
Cherokee Indian Reservation (N.C.)
Cherokee Indians
Cheyenne (Wyo.)
Cheyenne Canon (Colo.)
Cheyenne Frontier Days
Cheyenne Indians
Cheyenne Mountain (Colo.)
Chiapas (Mexico)
Chicago (Ill.)
Chicago, Milwaukee, and St. Paul Railway Company
Chichen Itza Site (Mexico)
Chichicastenango (Guatemala)
Chickasaw Indians
Chihuahua (Chihuahua, Mexico)
Chihuahua (Mexico : State)
Chilchinbeto (Ariz.)
Children
Chile
Chilkoot Pass
Chinantec Indians
Chinese
Chinese Americans
Chinle (Ariz.)
Choctaw Indians
Cholula de Rivadabia (Mexico)
Cimarron (Colo.)
Ciudad Guzman (Mexico)
Ciudad Juarez (Mexico)
Class 1901 Hall (Princeton, N.J.)
Class of 1877 Boathouse (Princeton, N.J.)
Class of 1877 Laboratory (Princeton, N.J.)
Class of 1887 Boat House (Princeton, N.J.)
Class of 1887 Boathouse (Princeton, N. J.)
Class of 1887 Boathouse (Princeton, N.J.)
Clay Street Hill Railroad
Clayton (N.M.)
Clear Creek Canyon (Colo.)
Cleveland Memorial Tower (Princeton, N.J.)
Cleveland Memorial Tower, Graduate College (Princeton, N.J.)
Cleveland Tower (Princeton, N.J.)
Cleveland Tower, Princeton University (Princeton, N.J.)
Cleveland, Grover 1837-1908 Homes and haunts
Clio Hall (Princeton, N.J.)
Clothing
Clubs
Cochiti (N.M.)
Cochiti Indians
Cocopa Indians
Coeur d'Alene (Idaho)
Colegio de Misioneros de Propaganda Fide de la Santa Cruz (Queretaro, Mexico)
College of Santa Fe
Colombia
Colonial Club (Princeton University)
Colonial Club (Princeton, N.J.)
Color photography
Colorado
Colorado Central Railroad Company
Colorado Midland Railway Company
Colorado River (Colo.-Mexico)
Colorado Smelting & Mining Co.
Colorado Springs (Colo.)
Colorado. General Assembly
Colorado. General Assembly. House of Representatives
Columbia River
Columbus (Ohio)
Comanche Indians
Commerce
Concord (Mass.)
Condon (Or.)
Conejos County (Colo.)
Congregation Emanu-El (San Francisco, Calif.)
Conover, George W.
Conservatory of Flowers (San Francisco, Calif.)
Cook, James
Coolidge, Calvin
Copan Site (Honduras)
Corcoran Gallery of Art
Cordoba (Mexico)
Cordova (Alaska)
Corpus Christi Festival
Cortes, Hernan
Corwin Hall (Princeton, N.J.)
Cottage Club (Princeton University)
Cottage Club (Princeton, N.J.)
Council Bluffs (Iowa)
Court Club (Princeton, N.J.)
Cowboys
Cree Indians
Creede (Colo.)
Creek Indians
Cripple Creek (Colo.)
Crocker, Charles
Crow Agency (Mont.)
Crow Indians
Crownpoint (N.M.)
Cuauhtemoc, Emperor of Mexico
Cuba
Cubero (N.M.)
Cuernavaca (Mexico)
Culiacan (Sinaloa, Mexico)
Cumpas (Mexico)
Cuna Indians
Custer, George Armstrong
Cuyler Hall (Princeton, N.J.)
Dakota Indians
Dallas (Tex.)
Dalles (Or.)
Dania Beach (Fla.)
Darien (Panama and Colombia)
Darling, Grace
Darlington (Okla.)
Dawson City (Ariz.)
Deadwood (S.D.)
Dean's Residence (Princeton, N.J.)
Death Valley (Calif. and Nev.)
Degti︠a︡rëv, Mikhail Vladimirovich
Delaware Indians
Delaware and Raritan Canal (N.J.)
Deming (N.M.)
Dennehotso (Ariz.)
Denver (Colo.)
Denver and Rio Grande Railway Company
Denver and South Park Railroad Construction and Land Company
Denver, South Park, and Pacific Railroad Company
Denver, South Park, and Pacific Railway Company
Des Moines (Iowa)
Deseret News Office
Detail views
Detroit (Mich.)
Dial Lodge (Princeton, N.J.)
Diaz, Porfirio
Dickinson Hall (Princeton, N.J.)
Dickson Mounds (Ill.)
Diegueno Indians
Dillion Hall (Princeton, N.J.)
Dillon Gymnasium (Princeton, N.J.)
Dillon Hall (Princeton, N.J.)
Dinky Station (Princeton, N.J.)
Dod Hall (Princeton, N.J.)
Dodd Hall (Princeton, N.J.)
Dodge Gate (Princeton, N.J.)
Dole, Sanford B. (Sanford Ballard)
Drama
Drumthwacket (Princeton, N.J.)
Duchesne (Utah)
Duchesne River (Utah)
Dulce (N.M.)
Dunwalke (Bedminster, N.J.)
Dwellings
Dwellings New Jersey Princeton
Eagle Calf (Blackfeet chief)
Eagle Gate (Salt Lake City, Utah)
East Canyon (Utah)
East College (Princeton, N.J.)
East Pyne (Princeton, N.J.)
East Pyne Hall (Princeton, N.J.)
Eastern Band of Cherokee Indians
Eaton, Marjorie
Echo (Utah)
Echo Canyon (Colo.)
Echo Creek (Utah)
Ecuador
Education
Education, Higher
Edwards Hall (Princeton, N.J.)
Edwards, Jonathan 1703-1758
Edwards, Jonathan, 1703-1758 1703-1758 Tomb
Egeria Park (Colorado)
Eidfjord (Norway : Kommune)
Ejercito Zapatista de Liberacion Nacional (Mexico)
Ekalaka (Mont.)
El Oro de Hidalgo (Mexico)
El Paso (Tex.)
El Paso County (Colo.)
El Porvenir de Velazco Suarez (Mexico)
Election monitoring Russia (Federation) Moscow 21st century
Elections Russia (Federation) Moscow History 21st century Sources
Elizabeth (N.J.)
Ellensburg (Wash.)
Elm Club (Princeton, N.J.)
Emma Mine
Enchanted Mesa (N.M.)
Engineering
Engineering Quadrangle (Princeton, N.J.)
Eno Hall (Princeton, N.J.)
Escalante (Utah)
Escuintla (Guatemala)
Eskimos
Estes Park (Colo.)
Evans, Mount (Colo.)
Everglades (Fla.)
Executions and executioners
Exhibitions
Exterior views
Exterior views views
Eye-level views
Fairfax (S.D.)
Families
Faneuil Hall (Boston, Mass.)
Farmington (N.M.)
Feinberg Hall (Princeton, N.J.)
Ferris Thompson Gateway (Princeton, N.J.)
Fine Hall (Princeton, N.J.)
Firestone Library (Princeton, N.J.)
First Mesa (Mesa : Ariz.)
Fish Haven (Idaho)
Fisher Hall (Princeton, N.J.)
Fishing
FitzRandolph Gateway (Princeton, N.J.)
FitzRandolph Observatory (Princeton, N.J.)
Fitzgerald F. Scott (Francis Scott) 1896-1940 Manuscripts
Flathead Indian Reservation (Mont.)
Florida
Folsom (Calif.)
Food
Forbes College (Princeton, N.J.)
Forced migration
Forrestal Research Center (Princeton, N.J.)
Fort Abraham Lincoln (N.D.)
Fort Belknap Agency (Mont.)
Fort Collins (Colo.)
Fort Custer (Mont.)
Fort Defiance (Ariz.)
Fort Garland (Colo.)
Fort Hall Indian Reservation (Idaho)
Fort Keogh (Mont.)
Fort Lowell (Ariz.)
Fort Marcy (N.M.)
Fort McDowell Indian Reservation (Ariz.)
Fort McKenny (Wyo.)
Fort Pierre (S.D.)
Fort Point (San Francisco, Calif.)
Fort Qu'appelle (Sask.)
Fort Sam Houston (Tex.)
Fort Sill (Okla.)
Fort Snelling (Minn.)
Fort Thompson (S.D.)
Fort Totten Indian Reservation (N.D.)
Fort Washakie (Wyo.)
Fort Yellowstone (Wyo.)
Fort Yuma Reservation (Ariz. and Calif.)
Foulke Hall (Princeton, N.J.)
Four Corners Region
France
Fraser River (B.C.)
Frederic Sound (Alaska)
French, Daniel Chester 1850-1931
Frick Chemical Laboratory (Princeton, N.J.)
Frick Hall (Princeton, N.J.)
Frick Laboratory (Princeton, N.J.)
Frijoles Canyon (N.M.)
Frist Campus Center (Princeton, N.J.)
Fronteras (Sonora, Mexico)
Frontier and pioneer life
Gale Bay (Alaska)
Gall, Dakota chief
Gallatin Range (Mont.)
Gallup (N.M.)
Galveston (Tex.)
Garachine (Panama)
Garden of the Gods (Colorado Springs, Colo.)
Gardens
Gardiner (Mont.)
Garfield (Utah)
Garfield, James A. (James Abram)
Gateway Club (Princeton, N.J.)
Gateways New Jersey Princeton
Gauss Hall (Princeton, N.J.)
Gavioes Indians
Geographical Surveys West of the 100th Meridian (U.S.)
Geographical and Geological Survey of the Rocky Mountain Region (U.S.)
Geological and Geographical Survey of the Territories (U.S.)
Geology
George II, King of Great Britain 1683-1760
Georgetown (Colo.)
Geronimo
Gibbs, John Henry
Girls
Glacier Bay (Alaska)
Glacier National Park (Mont.)
Glen Eyrie (Colo.)
Glenwood Springs (Colo.)
Golden Gate (Calif. : Strait)
Golden Gate Park (San Francisco, Calif.)
Gordon Wu Hall (Princeton, N.J.)
Gorham (Mont.)
Graduate College (Princeton N.J.)
Graduate College (Princeton, N.J.)
Gran Quivira (N.M.)
Grand Canyon (Ariz.)
Grand Island (Alger County, Mich.)
Grand Island (Neb.)
Grand Junction (Colo.)
Grandin Farms (N.D.)
Great Salt Lake (Utah)
Great Sioux Reservation (N.D. and S.D.)
Great Smoky Mountains (N.C. and Tenn.)
Green Hall (Princeton, N.J.)
Green River (Wyo.-Utah)
Green School of Science (Princeton, N.J.)
Greenholm (Princeton, N.J.)
Greenland
Guadalajara (Mexico)
Guanajuato (Mexico)
Guatemala
Guatemala (Guatemala)
Guatemalans
Guaymas (Sonora, Mexico)
Gunnison (Colo.)
Gunnison County (Colo.)
Gustavo A. Madero (Mexico)
Guthrie (Okla.)
Guyot Hall (Princeton, N.J.)
Guyot House (Princeton, N.J.)
Gymnasium (Princeton, N.J.)
Haida Indians
Halekulnai Hotel
Halsted Observatory (Princeton, N.J.)
Hamilton Hall (Princeton, N.J.)
Hampton (Va.)
Hampton Normal and Agricultural Institute (Va.)
Handicraft
Hano (Ariz.)
Harney Peak (S.D.)
Harte, Bret
Harvey S. Firestone Memorial Library (Princeton, N.J.)
Haskell Institute
Havana (Cuba)
Havasupai Indians
Havasupai Reservation (Ariz.)
Hawaii
Hawaiians
Haxtun (Colo.)
Hayden, F. V. (Ferdinand Vandeveer)
Healy & Bigelow
Hearst, Millicent Willson
Helena (Mont.)
Henook-Makhewe- Kelenaka
Henry Hall (Princeton, N.J.)
Hetzel, Theodore Brinton
Hidalgo y Costilla, Miguel
Highway, Rene
Historical reenactments
Hodge Hall (Princeton Theological Seminary)
Hodge Hall (Princeton, N.J.)
Holbrook (Ariz.)
Holder Hall (Princeton, N.J.)
Holder Hall (Princeton, N.J.)y
Holy Cross, Mount of the (Colo.)
Honduras
Honolulu (Hawaii)
Hood River Valley (Or.)
Hood, Mount (Or.)
Hopi Indians
Hopkins Marine Station
Hotel El Tovar
Hotevilla (Ariz.)
Houston (Tex.)
Hovenweep National Monument (Utah and Colo.)
Hoyt Laboratory (Princeton, N.J.)
Hualapai Indians
Huambisa Indians
Huancayo (Junin, Peru)
Human remains (Archaeology)
Humboldt Canyon (Utah)
Humboldt County (Calif.)
Humboldt River (Nev.)
Hunkpapa Indians
Hunting
Hupa Indians
Idaho
Iglesia de Guadalupe (Zacatecas, Mexico)
Iglesia de San Fernando (Mexico City, Mexico)
Iglesia de San Jose (Guadalajara, Mexico)
Iglesia de la Santisima Trinidad (Mexico City, Mexico)
Iguala Canyon (Mexico)
Iguala de la Independencia (Mexico)
Illinois
Independence Hall (Philadelphia, Pa.)
Independent Order of Odd Fellows
Indian reservations
Indians of Central America
Indians of Mexico
Indians of North America
Indians of South America
Institute for Advanced Studies (Princeton, N.J.)
Institute for Defense Analysis (Princeton, N.J.)
Inter-Tribal Indian Ceremonial Association
Interior views
International Railway Company
Intertribal Indian Ceremonial (Gallup, N.M.)
Iolani Palace
Iowa
Iowa Indians
Iquitos (Peru)
Irapuato (Mexico)
Iroquois Indians
Isabella McCosh Infirmary
Isabella McCosh Infirmary (Princeton, N.J.)
Isleta Indians
Isleta Pueblo (N.M.)
Italy
Ivy Club (Princeton, N.J.)
Ivy Hall (Princeton, N.J.)
Ixtapalapa (Mexico)
Iztacalco (Mexico)
Iztaccihuatl (Mexico)
Jackson, Helen Hunt
Jadwin Gymnasium (Princeton, N.J.)
Jadwin Hall (Princeton, N.J.)
Jalapa Enriquez (Mexico)
James Peak Wilderness (Colo.)
Jamestown (Va.)
Jamestown Ter-centennial Exposition (1907)
Japanese Americans
Jay-Em Ranch (Wyo.)
Jemez Indians
Jemez Mountains (N.M.)
Jemez Pueblo (N.M.)
Jemez Springs (N.M.)
Jesus Christ
Jicarilla Indian Reservation (N.M.)
Jicarilla Indians
Jim, Rex Lee
John C. Green Engineering Building (Princeton, N.J.)
John C. Green School of Science (Princeton, N.J.)
Johns Hopkins University. Library
Johnson, Albert M.
Joline Hall (Princeton, N.J.)
Jones Hall (Princeton, N.J.)
Joseph Henry House (Princeton, N.J.)
Joseph, Nez Perce Chief
Joseph, Saint
Juanacatlan (Mexico)
Juarez (Chihuahua, Mexico)
Juarez Espinosa, Isabel
Juarez, Benito
Juneau (Alaska)
Kahnawake (Quebec)
Kanab Creek (Utah and Ariz.)
Kannara Canon (Utah)
Kanosh (Utah)
Kansa Indians
Kansas
Kansas City (Mo.)
Kasaan (Alaska)
Kayenta (Ariz.)
Keams Canyon (Ariz.)
Keeche Indians
Kelly, Luther Sage
Keokuk, Sauk chief
Keresan Indians
Kern County (Calif.)
Key and Seal Club (Princeton, N.J.)
Khodorkovskiĭ Mikhail 1963-
Kickapoo Indians
Kimball, Heber Chase
King, William Henry
Kingcome Inlet (B.C.)
Kingman (Ariz.)
Kings Canyon National Park (Calif.)
Kiowa Indians
Kirtland (Ohio)
Kirtland Temple
Klondike River Valley (Yukon)
Kommunisticheskai︠a︡ partii︠a︡ Rossiĭskoĭ Federat︠s︡ii
Ku-Klux Klan (1866- 1869)
Kykotsmovi (Ariz.)
Labor unions
Lac du Flambeau (Wis.)
Lacandon Indians
Lagos de Moreno (Mexico)
Laguna (N.M.)
Laguna Indians
Lake Superior and Mississippi Railroad Company
Lakes New Jersey Princeton
Lame Deer (Mont.)
Lander (Wyo.)
Lane, James Henry
Lapwai (Idaho)
Laramie (Wyo.)
Laramie River (Colo. and Wyo.)
Largon Canyon (N.M.)
Larrainzar (Mexico)
Las Cruces (N.M.)
Las Vegas (N.M.)
Las Vegas (Nev.)
Laughlin Hall (Princeton, N.J.)
Lawrence (Kan.)
Leadville (Colo.)
Leaning Tower (Pisa, Italy)
Lebedev Platon 1959-
Lee Ivy L. (Ivy Ledbetter) 1877-1934
Lerma River (Mexico)
Levichev, Nikolaĭ Vladimirovich
Lewis Thomas Laboratory (Princeton, N.J.)
Lexington (Mass.)
Liberalʹno-demokraticheskai︠a︡ partii︠a︡ Rossii
Liberty Bell
Libraries New Jersey Princeton
Lick Observatory
Lincoln, Mary Todd
Lion House (Salt Lake City, Utah)
Lipan Indians
Literature
Little Bighorn Battlefield (Mont.)
Little Bighorn, Battle of the, Mont., 1876
Little Cottonwood Canyon (Utah)
Little Crow
Little Hall (Princeton, N.J.)
Livermore (Calif.)
Lockhart Hall (Princeton, N.J.)
Logan Canyon (Utah)
Longs Peak (Colo.)
Los Angeles (Calif.)
Los Angeles City Hall (Los Angeles, Calif.)
Los Cerrillos (N.M.)
Louisiana Purchase Exposition (1904 : Saint Louis, Mo.)
Loup River (Neb.)
Lovers Lane (Princeton, N.J.)
Lower Pyne (Princeton, N.J.)
Luiseno Indians
Lukachukai (Ariz.)
Lummis, Charles Fletcher
Machinery
Mackenzie River (N.W.T.)
Maclean House (Princeton, N.J.)
Madero, Francisco I.
Madison Hall (Princeton, N.J.)
Magnetic Observatory (Princeton, N.J.)
Maine (Battleship)
Mancos Site (Colo.)
Mancos Valley (Colo.)
Mandan (N.D.)
Mandan Indians
Manitoba
Manitou Park (Colo.)
Manitou Springs (Colo.)
Manitou and Pike's Peak Railway
Manners and customs
Manti (Utah)
Many Farms (Ariz.)
Manzanita (Calif.)
Marble Canyon (Coconino County, Ariz. : Canyon)
Maricopa Indians
Mariposa Grove (Calif.)
Marquand Chapel (Princeton, N.J.)
Marquand Library (Princeton, N.J.)
Marshall Pass (Colo.)
Martinez (Calif.)
Marx Hall (Princeton, N.J.)
Maryland
Marysville (Calif.)
Massachusetts
Matamoros (Coahuila, Mexico)
Mather Sun Dial (Princeton, N.J.)
Maximilian, Emperor of Mexico
Mayas
Mayors Russia (Federation) Moscow Elections
McCarter Theatre (Princeton, N.J.)
McCarter Theatre Center (Princeton, N.J.)
McCormick Hall (Princeton, N.J.)
McCosh Hall (Princeton, N.J.)
McCosh Infirmary (Princeton, N.J.)
McCosh Walk (Princeton, N.J.)
McKinley, William
McLaughlin (S.D.)
Medical care
Melʹnikov, I. I. (Ivan Ivanovich)
Memaloose Island (Wash.)
Menchu, Rigoberta
Menominee Indians
Mercer, Hugh ca. 1725-1777
Merdo (S.D.)
Merida (Mexico)
Mesa County (Colo.)
Mesa Verde National Park (Colo.)
Mescalero Indian Reservation (N.M.)
Mesilla (N.M.)
Mesilla Valley (N.M.)
Metlakatla (Alaska)
Mexicaltzingo (Distrito Federal, Mexico)
Mexican Americans
Mexican-American Border Region
Mexicans
Mexico
Mexico City (Mexico)
Mexico, Valley of (Mexico)
Mexico. Ejercito
Miami (Fla.)
Miami Indians
Miami River (Fla.)
Michigan
Middle Park (Colo.)
Midland (S.D.)
Mikasuki Indians
Miners
Mines and mineral resources
Minneapolis (Minn.)
Minnehaha Falls (Minn.)
Minnesota
Minute Man National Historical Park (Mass.)
Mishongnovi (Ariz.)
Mission La Purisima Concepcion (Calif.)
Mission San Carlos Borromeo (Carmel, Calif.)
Mission San Gabriel Arcangel (San Gabriel, Calif.)
Mission San Jose (Alameda County, Calif.)
Mission San Jose y San Miguel de Aguayo (San Antonio, Tex.)
Mission San Juan Capistrano
Mission San Luis Obispo de Tolosa (San Luis Obispo, Calif.)
Mission San Miguel (Santa Fe, N.M.)
Mission San Miguel Arcangel (San Miguel, Calif.)
Mission San Xavier del Bac (Tucson, Ariz.)
Missions
Mississippi River
Missouri
Missouri Indians
Missouri River Valley
Mitla Site (Mexico)
Mitrokhin, S. S. (Sergeĭ S.)
Moctezuma (Mexico)
Modoc Indians
Moenkopi (Ariz.)
Moenkopi Plateau (Ariz.)
Mohave Indians
Mohawk Indians
Mojave Desert (Calif.)
Mono Indians
Mono Lake (Calif.)
Montana
Montana Central Railway Company
Montauk Indians
Monte Vista (Colo.)
Monterey (Calif.)
Monterrey (Mexico)
Montezuma Castle (Ariz.)
Montezuma Castle National Monument (Ariz.)
Monument Park (El Paso County, Colo.)
Monument Valley (Ariz. and Utah)
Monuments
Monuments New Jersey Princeton
Morelia (Michoacan de Ocampo, Mexico)
Morgan County (Utah)
Mormons
Morona-Santiago (Ecuador)
Morrison (Colo.)
Morven (Princeton, N.J.)
Morven Home (Princeton, N.J.)
Moscow (Russia) Politics and government 21st century Sources
Mosher (S.D.)
Mount Olivet Cemetery
Mount Shasta (Calif.)
Mount Vernon (Va.)
Mountains
Mountains Colorado
Muir Glacier (Alaska)
Murdo (S.D.)
Murray-Dodge Hall (Princeton, N.J.)
Museums
Musical instruments
Nacori Chico (Mexico)
Nambe (N.M.)
Napa (Calif.)
Napa County (Calif.)
Napa Insane Asylum
Nassau Hall (Princeton, N.J.)
Nassau Inn (Princeton, N.J.)
Nassau Street (Princeton, N.J.)
Natural disasters
Nature
Nauvoo (Ill.)
Navajo Indian Reservation
Navajo Indians
Navajo Methodist Mission School (Farmington, N.M.)
Navalʹnyĭ, Alekseĭ
Nebraska
Nevada
Nevada County (Calif.)
New Gymnasium (Princeton, N.J.)
New Jersey
New Jersey Milling and Furnace Co.
New Library (Princeton, N.J.)
New Little Hall (Princeton, N.J.)
New Mexico
New South (Princeton, N.J.)
New York
New York (N.Y.)
Newcastle (Calif.)
Newcastle (Wyo.)
Nez Perce Indians
Nightingale Mine (Colo.)
Norias (Tex.)
North Carolina
North Dakota
North Logan (Utah)
Northern Pacific Railroad Company
Northwest Territories
Norway
Nuestra Senora de los Remedios (Church : Cholula, Mexico)
O'Neil, Bucky
Oahu (Hawaii)
Obʺedinenie "I︠A︡bloko"
Ogden (Utah)
Ogden Canyon (Utah)
Oglala Indians
Ohio
Oil wells
Ojibwa Indians
Oklahoma
Oklahoma City (Okla.)
Old Bets
Old State House (Boston, Mass.)
Old Washington Spring (Princeton, N.J.)
Older people
Omaha (Neb.)
Omaha Indian Reservation (Neb.)
Omaha Indians
Omealca (Mexico)
One Eighty-Five Nassau Street (Princeton, N.J.)
Ontario
Oposura Valley (Mexico)
Oraibi (Ariz.)
Ordnance
Oregon
Oregon Caves National Monument (Or.)
Oregon Railway and Navigation Company
Oregon Short Line and Utah Northern Railway Company
Orizaba (Veracruz-Llave, Mexico)
Orizaba, Pico de (Mexico)
Osage Indians
Osborne (Kan.)
Oto Indians
Ottawa Indians
Our Lady of Guadalupe Church (Santa Fe, N.M.)
Ouray (Colo.)
Outdoor life
Overhead views
Owen's Hot Springs (Colo.)
Pachacamac Site (Peru)
Pacific Railroad Company
Pagosa Springs (Colo.)
Paiute Indians
Palace Hotel (San Francisco, Calif.)
Palacio Nacional (Mexico)
Palacio de Cortes (Cuernavaca, Mexico)
Palacio de Nuestra Senora de Guadalupe (Monterrey, Mexico)
Palenque (Chiapas, Mexico)
Palisade (Colo.)
Palmer House (Princeton, N.J.)
Palmer Physical Laboratory (Princeton, N.J.)
Palmer Square (Princeton, N.J.)
Palmer Stadium (Princeton, N.J.)
Palo Alto (Calif.)
Palominas (Ariz.)
Pamunkey Indians
Panama
Pantelho (Mexico)
Papaloapan River (Mexico)
Paraguay
Parker, Quanah
Parks
Pasadena (Calif.)
Patton Hall (Princeton, N.J.)
Patzcuaro (Mexico)
Patzcuaro, Lake (Mexico)
Pawnee (Okla.)
Pawnee Bill
Pawnee Bill's Historical Wild West, Indian Museum, and Encampment
Pawnee Indians
Pecos (N.M.)
Pecos National Monument (N.M.)
Pecos River (N.M. and Tex.)
Peltier, Leonard
Pendleton (Or.)
Penobscot Indians
Peru
Petenwell Lake (Wis.)
Philosophical Hall (Princeton, N.J.)
Phoenix (Ariz.)
Picuris (N.M.)
Piegan Indians
Pierre (S.D.)
Pierson House (Princeton, N.J.)
Pikes Peak (Colo.)
Pima Indians
Pine Creek (Ariz.)
Pine Ridge Indian Reservation (S.D.)
Pisa (Italy)
Pitkin (Gunnison County, Colo.)
Placer County (Calif.)
Platte River Valley (Neb.)
Plaza de la Constitución (Mexico City, Mexico)
Pleasanton (Calif.)
Plenty Coups, Chief of the Crows
Pocahontas
Poe Field (Princeton, N.J.)
Polacca (Ariz.)
Political campaigns Russia (Federation) Moscow History 21st century Sources
Politicheskai︠a︡ partii︠a︡ "Edinai︠a︡ Rossii︠a︡"
Pomo Indians
Ponca Indians
Popocatepetl (Mexico)
Port Arthur (Tex.)
Portland (Or.)
Post office buildings New Jersey Princeton
Posters
Potawatomi Indians
Powell, John Wesley
Pratt, Richard Henry
Presbyterian Church
Presbyterians
Prescott (Ariz.)
Presidio of San Francisco (Calif.)
Price River (Utah)
Prince, L. Bradford (Le Baron Bradford)
Princeton (N.J.)
Princeton (N.J.) Battlefields
Princeton (N.J.) Buildings
Princeton (N.J.) Monuments
Princeton (N.J.) Princeton Battlefield State Park (Princeton, N.J.)
Princeton Battle Monument (Princeton, N.J.)
Princeton Battlefield State Park (Princeton, N.J.)
Princeton Cemetery (Princeton, N.J.)
Princeton Charter Club (Princeton, N.J.)
Princeton Forrestal Center (Princeton, N.J.)
Princeton Home of President Wilson (Princeton, N.J.)
Princeton Inn (Princeton, N.J.)
Princeton Junction (Princeton, N.J.)
Princeton Quadrangle Club (Princeton, N.J.)
Princeton Theological Seminary (Princeton, N.J.)
Princeton Theological Seminary Buildings
Princeton Theological Seminary. Library
Princeton Tower Club (Princeton, N.J.)
Princeton University
Princeton University (Princeton, N.J.)
Princeton University Architecture
Princeton University Art Museum (Princeton, N.J.)
Princeton University Buildings
Princeton University Charters
Princeton University Library (Princeton, N.J.)
Princeton University Ordnance
Princeton University Presidents
Princeton University Stadium (Princeton, N.J.)
Princeton University Statues
Princeton University Trustees
Princeton University. Cap and Gown Club
Princeton University. Chapel
Princeton University. Chapel.
Princeton University. Dept. of Geology
Princeton University. Graduate School.
Princeton University. Library
Princeton University. Library.
Princeton Universty.
Princeton, Mount (Colo.)
Princeton, N.J. Streets
Princeton, The Gymnasium (Princeton, N.J.)
Prisoners
Procter Dining Hall (Princeton, N.J.)
Procter, William Cooper, 1862-1934
Proctor Memorial Hall (Princeton, N.J.)
Progreso (Yucatan, Mexico)
Promontory Summit (Utah)
Prospect House (Princeton, N.J.)
Prospect Street (Princeton, N.J.)
Puebla (Mexico)
Pueblo (Colo.)
Pueblo Indians
Pueblos
Pulpit Rock (Utah)
Punta Arenas (Chile)
Pyne Hall (Princeton, N.J.)
Pyramid Harbor (Alaska)
Quebec
Quebec (Quebec)
Quechua Indians
Queretaro (Mexico)
Quezaltenango (Guatemala)
Railroads
Rain in the Face
Rainier, Mount (Wash.)
Ramona Industrial School for Indian Girls of the Southwest (Santa Fe, N.M.)
Rapid City (S.D.)
Raton (N.M.)
Raymond Hotel (Pasadena, Calif.)
Red Cloud
Red River of the North
Redlands (Calif.)
Redwood City (Calif.)
Religion
Reno (Nev.)
Reno, Marcus A. (Marcus Albert)
Renville, Gabriel
Respublikanskai︠a︡ partii︠a︡ Rossiĭskoĭ Federat︠s︡ii
Reunion Hall (Princeton, N.J.)
Reynolds, Charley
Rhode Island
Rice Lake (Wis.)
Richmond (Va.)
Rijmes, Joanne
Rio Blanco (River : Mexico)
Rio Grande
Rio Grande Western Railway Company
Rites and ceremonies
Rivers New Jersey Princeton
Riverside (Calif.)
Roads New Jersey Princeton
Robertson Hall (Princeton, N.J.)
Robertson, Merle Greene
Roberval (Quebec)
Rocky Mountain National Park (Colo.)
Rocky Mountains
Rodman Wanamaker Expedition
Rollins, Philip Ashton
Roosevelt, Theodore
Rosebud Indian Reservation (S.D.)
Rosedale (Colo.)
Ross Valley (Calif.)
Ross, William P. (William Potter)
Rough Rock Demonstration School
Royal Gorge (Colo.)
Ruinas de Ake (Mexico)
Ruins
Rushville (Neb.)
Russell Sage Tower (Princeton, N.J.)
Russell, Charles M. (Charles Marion)
Russia
Sabine, Cape (Alaska)
Sacramento (Calif.)
Sacramento River (Calif.)
Sage Land & Improvement Co.
Sailors
Saint Anthony Falls (Minn.)
Saint Croix River (Wis. and Minn.)
Saint Helena, Mount (Calif.)
Saint Louis (Mo.)
Saint Louis River (Minn. and Wis.)
Saint Michael (Alaska)
Saint Paul (Minn.)
Salish Indians
Salishan Indians
Salt Lake City (Utah)
Salt Lake Temple
Salt Lake Tribune (Firm)
Sami (European people)
San Angel (Mexico)
San Antonio (Tex.)
San Bernardino (Calif.)
San Buenaventura Mission
San Carlos (Ariz.)
San Diego (Calif.)
San Diego County (Calif.)
San Felipe Pueblo (N.M.)
San Fernando (Calif.)
San Fernando Cathedral (San Antonio, Tex.)
San Fernando Valley (Calif.)
San Fernando, Rey de España (Mission : San Fernando, Calif.)
San Francisco (Calif.)
San Francisco (Church : Santa Fe, N.M.)
San Francisco Earthquake and Fire, Calif., 1906
San Francisco Mountains
San Gabriel (Calif.)
San Gabriel River Valley (Calif.)
San Ildefonso (N.M.)
San Jose (Calif.)
San Juan Bautista (Calif.)
San Juan Bautista (Mission : San Juan Bautista, Calif.)
San Juan Capistrano (Calif.)
San Juan County (Colo.)
San Juan Pueblo (N.M.)
San Juan River (Colo.-Utah)
San Juan River Valley (Colo.-Utah)
San Juan Teotihuacan (Mexico)
San Juan Zautla (Mexico)
San Lorenzo Valley (Calif.)
San Luis Obispo (Calif.)
San Luis Potosi (Mexico)
San Luis Rey Mission (Calif.)
San Miguel (Calif.)
San Pablo Villa de Mitla (Mexico)
San Pedro (N.M.)
San Rafael (N.M.)
Sanostee (N.M.)
Santa Ana (N.M.)
Santa Anita (Mexico)
Santa Barbara (Calif.)
Santa Barbara Mission
Santa Clara County (Calif.)
Santa Clara Pueblo (N.M.)
Santa Cruz (Calif.)
Santa Cruz County (Calif.)
Santa Cruz Mission
Santa Cruz Narrow Gauge Railway
Santa Fe (N.M.)
Santa Fe River (N.M.)
Santa Gertrudis (Oaxaca, Mexico)
Santa Inés Mission (Solvang, Calif.)
Santa Margarita Valley (Calif.)
Santa Monica (Calif.)
Santa Rita (N.M.)
Santa Rosa (Church : Queretaro, Mexico)
Santo Domingo Pueblo (N.M.)
Saratoga (Wyo.)
Saskatchewan
Sauk Indians
Scheide House (Princeton, N.J.)
Schele, Linda
Schlatter, Francis
School of Architecture (Princeton, N.J.)
School of Science, John C. Green (Princeton, N.J.)
Schools
Schueler & Coors
Schultz Laboratory (Princeton, N.J.)
Scott, Walter E.
Scott, Winfield
Scotty's Castle (Calif.)
Seattle (Wash.)
Second Mesa (Ariz. : Mesa)
Seeley G. Mudd Manuscript Library (Princeton, N.J.
Seeley G. Mudd Manuscript Library (Princeton, N.J.)
Seminole Indians
Seneca Indians
Seri Indians
Seventy-Nine Hall (Princeton, N.J.)
Seward (Alaska)
Shasta County (Calif.)
Shawnee Indians
Sheep Camp (Alaska)
Sheldon Jackson School (Sitka, Alaska)
Sheridan (Wyo.)
Sheridan County (Neb.)
Sherman (S.D.)
Sherman Ranch (Ellsworth County, Kan.)
Sherman Ranch (Kan.)
Shinnecock Indians
Shipaulovi (Ariz.)
Shipyards
Shoshoni Indians
Shungopavi (Ariz.)
Sichomovi (Ariz.)
Sierra Bonita Ranch (Ariz.)
Sierra Madre (Mexico)
Sierra Nevada (Calif. and Nev.)
Sihasapa Indians
Siksika Indians
Siletz (Or.)
Siletz Indians
Silver Chief Mine
Silver City (N.M.)
Silver Plume (Colo.)
Silverton (Colo.)
Sioux Falls (S.D.)
Sioux Nation Treaties, etc. United States, 1868, Nov. 7
Siskiyou Mountains (Calif. and Or.)
Sitka (Alaska)
Sitka Training School (Sitka, Alaska)
Sitting Bull
Slave Indians
Slaves
Smith, Bathsheba W. Bigler
Smith, Emma Hale
Smith, Hyrum
Smith, John
Smith, Joseph
Smith, Joseph Fielding
Smithsonian Institution
Smoki People, Inc.
Sna Jtz'ibajom
Snake River Valley (Wyo.-Wash.)
Snowdrift (N.W.T.)
Snyder family
Sobi︠a︡nin, Sergeĭ Semenovich 1958-
Soboba Indian Reservation (Calif.)
Socorro (Colombia)
Socorro (N.M.)
Soldiers
Solvang, Calif.
Sonoma County (Calif.)
Sonora (Mexico : State)
Sonora River Valley (Mexico)
Soto, Jock
South Boulder Creek (Colo.)
South Carolina
South Dakota
South Pacific Coast Railroad
South Pass (Wyo.)
South Platte River (Colo. and Neb.)
Southern Pacific Railroad Company
Southern Ute Indian Reservation (Colo.)
Spanish Fork Canyon (Utah)
Spelman Hall (Princeton, N.J.)
Spokane (Wash.)
Sports
Spotted Tail
Spravedlivai︠a︡ Rossii︠a︡ (Political party)
Springs
Springs New Jersey Princeton
Spry, William
St. Paul Winter Carnival
Stacher, Samuel Franklin
Stafford Little Hall (Princeton, N.J.)
Standing Rock Indian Reservation (N.D. and S.D.)
Stanford University
Stanford University. Museum of Art
Stanford, Leland
Stanhope Hall (Princeton, N.J.)
Statues New Jersey Princeton
Stevenson Hall (Princeton, N.J.)
Stockbridge Indians
Stockton (Calif.)
Stockton, Richard 1730-1781 Homes and haunts
Stony Brook (Hunterdon County and Mercer County, N.J.)
Streets New Jersey Princeton
Subways
Sulphur Springs (Humboldt County, Nev.)
Sundials New Jersey Princeton
Swimming Pool (Princeton, N.J.)
Sylvan Lake (S.D.)
Syracuse (Utah)
Tabernacle (Salt Lake City, Utah)
Tacoma (Wash.)
Tacuba (Mexico City, Mexico)
Taft, William H. (William Howard)
Tahoe, Lake, Watershed (Calif. and Nev.)
Taku Glacier (Alaska)
Taller Lingüístico Maya
Tamiami Trail (Fla.)
Tampico (Tamaulipas, Mexico)
Tanoan Indians
Taos Indians
Taos Pueblo (N.M.)
Taverns (Inns) Princeton, N.J.
Tawakoni Indians
Taylor, John
Teatro Juárez (La Paz, Baja California Sur, Mexico)
Technology
Tehuantepec (Mexico)
Telluride (Colo.)
Tenino Indians
Tennis courts New Jersey Princeton
Teotihuacan Site (San Juan Teotihuacan, Mexico)
Teotihuacan Valley (Mexico)
Tepeaca (Mexico)
Terrace Club (Princeton, N.J.)
Tesuque Pueblo (N.M.)
Tesuque River Valley (N.M.)
Teton Range (Wyo. and Idaho)
Tewa Indians
Texas
Texas Rangers
Thanet Lodge (Princeton, N.J.)
Third Mesa (Ariz.)
Third World Center (Princeton, N.J.)
Thompson, A. H. (Almon Harris)
Thompson, John Eric Sidney, Sir
Thunder Bay (Ont.)
Tiburon Island (Mexico)
Tiger Inn (Princeton University)
Tiger Inn (Princeton, N.J.)
Tihosuco (Mexico)
Tiwa Indians
Tiwanaku Site (Bolivia)
Tlaquepaque (Mexico)
Tlingit Indians
Tohono O'Odham Indians
Toltecs
Toluca de Lerdo (Mexico)
Tombs
Tonkawa Indians
Toronto Dance Theatre
Tourists
Tower Club (Princeton, N.J.)
Trans-Mississippi and International Exposition (1898 : Omaha, Neb.)
Transportation
Treaties
Truckee River (Calif. and Nev.)
Tuba City (Ariz.)
Tucson (Ariz.)
Tula de Allende (Mexico)
Tulelake (Calif.)
Tuolumne County (Calif.)
Tututni Indians
Uinta Indians
Uinta Mountains (Utah and Wyo.)
Union Depot (Denver, Colo.)
Union Pacific Railroad Company
United States
United States Capitol (Washington, D.C.)
United States Indian School (Carlisle, Pa.)
United States Military Academy
United States Mint
United States. Army
United States. Army. History. Punitive Expedition into Mexico, 1916
United States. Army. Signal Corps
United States. Congress. House
United States. Congress. Senate
United States. Navy
United States. Office of Indian Affairs. Fort Belknap Agency
United States. Office of Indian Affairs. Los Pinos Agency
United States. Office of Indian Affairs. Mescalero Agency
United States. Office of Indian Affairs. Spotted Tail Agency
United States. Office of Indian Affairs. Standing Rock Agency
Universities and colleges
University Chapel (Princeton, N.J.)
University Cottage Club (Princeton, N.J.)
University Field (Princeton, N.J.)
University Gymnasium (Princeton, N.J.)
University Hall (Princeton, N.J.)
University Library (Princeton, N.J.)
University Place (Princeton, N.J.)
Uruapan del Progreso (Mexico)
Utah
Utah Pioneer Jubilee (1897 : Salt Lake City, Utah)
Ute Indians
Ute Pass (Teller County, Colo.)
Uxmal Site (Mexico)
Valentine (Neb.)
Vallejo (Calif.)
Venice (Los Angeles, Calif.)
Ventura (Calif.)
Veracruz (Mexico)
Vernal (Utah)
Veta Pass (Colo.)
Villa, Pancho
Virginia
Waco Indians
Wadsworth (Nev.)
Waimea (Oahu, Hawaii)
Walker Hall (Princeton, N.J.)
Walker House
Walla Walla (Wash.)
Wallace, Lew
Walpi Pueblo (Ariz.)
War
Wasco Indians
Washakie
Washington
Washington (D.C.)
Washington Street (Princeton, N.J.)
Washington, George
Washo Indians
Watonga (Okla.)
Weapons
Weber Canyon (Utah)
Weber River (Utah)
West (U.S.)
West College (Princeton, N.J.)
West Point (N.Y.)
Western Apache Indians
Western Federation of Miners
Westland (Princeton, N.J.)
Wetmore, Helen Cody
Weyman House (Princeton, N.J.)
Whalen (Russia)
Wheeler, George M. Wheeler (George Montague)
Whig Hall (Princeton, N.J.)
Whig Hall (Princeton, N.J.) Clio Hall (Princeton, N.J.)
Whipple Barracks (Ariz.)
White Bull, Joseph
White House (Washington, D.C.)
White Sulphur Springs (Calif.)
Wichita Indians
Wilcox Hall (Princeton, N.J.)
Willow Island (Neb.)
Winnebago Indians
Winnemucca (Nev.)
Winona and Saint Peter Railroad Co.
Wisconsin
Wisconsin Dells (Wis.)
Wisconsin River (Wis.)
Witherspoon Hall (Princeton, N.J.)
Wolf ritual
Women
Woodrow Wilson School of Public and International Affairs
Woodruff, Wilford
Woolworth Center for Musical Studies (Princeton, N.J.)
World's Columbian Exposition (1893 : Chicago, Ill.)
Wounded Knee (S.D.)
Wounded Knee Massacre, S.D., 1890
Wrangell (Alaska)
Wrangell Narrows (Alaska)
Wright Hall (Princeton, N.J.)
Wyandot Indians
Wyoming
Yakama Indians
Yantz family
Yaqui Indians
Yellow Robe, Chauncey
Yellowstone National Park
Yellowstone River
Yesteta (Tex.)
Yokuts Indians
Yosemite National Park (Calif.)
Yosemite Valley (Calif.)
Young, Brigham
Yucatan (Mexico : State)
Yukon River (Yukon and Alaska)
Yuma Indians
Zacatecas (Zacatecas, Mexico)
Zia Indians
Zuni (N.M.)
Zuni Indians
Zuni Mountains (N.M.)
exterior views
```
