# NPC角色XML

## 如何開始

新的XML裡開頭結尾標籤寫法如下
````
<?xml version="1.0" encoding="utf-8"?>
<NPCCharacters>

</NPCCharacters>>
````
一個NPCCharacters中，其實可以寫無數個角色在裡頭。
每當製作一個新的角色，要用**NPCCharacter**這個標籤包著
````
  <NPCCharacter>
  </NPCCharacter>
````

接下來可以開始寫關於角色的詳細資訊了

## 基本資訊 NPCCHaracter
每個角色的基本資訊，\
基本上都是寫在**NPCCharacter**開頭標籤的項目裡，如下
````
  <NPCCharacter id="spc_wanderer_template_1_tbh"
                name="{=TUAZmuPgEN}the Beast Hunter"
                voice="curt"
                age="25"
                default_group="Archer"
                is_template="true"
                is_female="false"
                is_hero="true"
                culture="Culture.battania"
                occupation="Wanderer">
   ...
  </NPCCharacter>
````
如果看不懂怎麼寫，可以參考[這篇](https://github.com/chinotauku/MB2NPCTemplates/wiki/1_2-%E5%9F%BA%E6%9C%AC%E7%9A%84XML%E8%88%87%E6%A8%A1%E7%B5%84META#xml%E7%9A%84%E5%9F%BA%E6%9C%AC%E8%AA%9E%E6%B3%95)來學習寫XML的項目

下面是角色的每個項目詳細列表
- **id**  程式中識別ID ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 雙引號(")內只能寫 英文、數字和_
- **name**  名字 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 雙引號(")內寫法是 {=文本翻譯用亂數代號}名字 
- **voice** 聲調
  >目前有底下這幾種\
curt ironic earnest softspoken 
- **age** 年齡 (正整數數值)
  > 照遊戲內預設成年年齡來說，會是20以上
- **default_group** 預設隊伍群組 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 遊戲隊伍裡的分類，有這幾種: \
Infantry, Cavalry, Ranged, HorseArcher, Skinrmisher, HeavyInfantry, LightCavalry, HeavyCavalry\
對應遊戲中的隊伍分類
- **is_template** 是否為範本 ([布林值](https://zh.wikipedia.org/zh-tw/%E5%B8%83%E6%9E%97_(%E8%B3%87%E6%96%99%E9%A1%9E%E5%9E%8B)))
  > 如果為是"True"，\
那麼會隨著遊戲進行，自動產生以這角色為範本的新角色
- **is_hero** 是否為英雄 ([布林值](https://zh.wikipedia.org/zh-tw/%E5%B8%83%E6%9E%97_(%E8%B3%87%E6%96%99%E9%A1%9E%E5%9E%8B)))\
  > 應該是與有領地的領主有關，流浪者這邊設false也沒關係
- **is_female** 是否為女性角色 ([布林值](https://zh.wikipedia.org/zh-tw/%E5%B8%83%E6%9E%97_(%E8%B3%87%E6%96%99%E9%A1%9E%E5%9E%8B)))
- **culture** 文化 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 雙引號(")內寫法是 Culture.文化ID\
 \
在Native裡，文化ID有這幾種: empire, sturgia, battania, vlandia, aserai, khuzait
- **Occupation** 身份 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 目前已知身份有這幾種:\
NotAssigned(無身份)\
Lord(領主)\
[村莊] Headman (頭領/頭人)、RuralNotable (地主)\
[城鎮] Artisan 工藝師、Merchant (商人)、GangLeader(幫派領袖)\
Wanderer (流浪者/可招募同伴)\
Outlaw (法外者)\
還有一個目前還沒有看到的 Preacher (傳道者/傳播者)
- **civilianTemplate** 市民定裝範本參考對象 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 預設好的裝備定裝模板，省去一個個自訂的時間
- **battleTemplate** 戰鬥定裝範本參考對象 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 同上
- **skill_template** 技能範本參考對象 ([字串](https://zh.wikipedia.org/zh-tw/%E5%AD%97%E7%AC%A6%E4%B8%B2))
  > 同上，是預設技能模板

\
\
接下來的標籤，基本上都是包在**NPCCharacter**標籤裡的子項目。
## 臉部 face
每個角色的臉部代碼，可以參考[**捏角色與輸出代碼**](https://github.com/chinotauku/MB2NPCTemplates/wiki/1_3-%E6%8D%8F%E8%A7%92%E8%89%B2%E8%88%87%E8%BC%B8%E5%87%BA%E4%BB%A3%E7%A2%BC)來輸出代碼

標籤結構
````
<face>
 ...
</face>
````

而子類別標籤主要有這兩種
- **face_key_template** (字串)
  > 基本寫法\
  <face_key_template value="參考對象標籤名稱" />
  預設的產生器參考對象，常見的有底下兩種\
  NPCCharacter.villager_文化ID\
  NPCCharacter.townswoman_文化ID\
- **BodyProperties **(字串)
  > <BodyProperties version="4" age="21".../>\
  就是角色代碼
  >> 流浪者/可招募同伴的年齡、體型基本上在這邊不適用

並寫可以額外指定髮型與鬍子
- **hair_tags**
  > 基本寫法\
  <hair_tag name ="髮型名稱"/>\
  \
  已知髮型標籤有這幾種\
  >> 男性\
  Bald, Ponytail, LongAndBushy, TiedAcrossBack, SlickedShort,
           PartedAndCombedBack,Tousled, BraidedAndLong, Short, HighPonytail, 
           Mohawk, PageBoy, Bowl, ShortAndThin, SlickedLong \
  \
  女性 (如果不行，請把中間大寫的英文字母替換成"_小寫英文字母")\
  Bald, LongOverShoulder, TiedLongOverShoulder, AboveShoulderLength, TiedInBack, 
          BraidedInBack, ShoulderLengthTied, Short, Cornrows, CornrowMohawk, 
          BraidedAboveEars, Ukrainian, VeryShort, Resting_on_shoulders, Bobbed
- **beard_tags**
  > 基本寫法\
  <beard_tag name ="鬍型名稱"/>\
  \
  已知鬍型標籤有這幾種 (如果不行，請把中間大寫的英文字母替換成"_小寫英文字母")\
  >> NoBeard (Cleanshaven), ThinMustache, MustacheAndPatch,MediumMustache,WaxedMustache,DrooptyMustache,
          LightGoatee, BushyGoatee, WaxedBreadWithShavedCheeks, BeardWithShavedCheeks, TrimmedDutch, Sideburns,
          MediumDutch, LightShortBeard, HeavyShortBeard, PointedShortBeard, LightBeard, HeavyLongBeard, LongScragglyBeard, LongTiedBeard,
          DroopingMustacheAndBeard, TiedBeardShavenCheeks, DutchTiedBeard

\
接下來我以底下這個角色為範例，講解上面這一大段\
![範例角色](https://github.com/chinotauku/MB2NPCTemplates/blob/master/githubResources/images/template_face.png)

這角色的代碼是
````
<BodyProperties version="4" age="25.84" weight="0.5" build="0.5"  key="0028C80CC00022838B847B9BCACDB50E11FF879679942BB891A5FE077500B3D601A776130A95E458000000000000000000000000000000000000000067447005"  />
````

轉換到**face**這個標籤裡會是這樣
````
<face>
 <BodyProperties version="4" age="25.84" weight="0.5" build="0.5"  key="0028C80CC00022838B847B9BCACDB50E11FF879679942BB891A5FE077500B3D601A776130A95E458000000000000000000000000000000000000000067447005"  />
</face>
````
再來因為髮型與鬍型會被Wanderer(流浪者)這個身份隨機洗掉，\
所以必須額外指定標籤，完整語法會長這樣
````
<face>
 <BodyProperties version="4" age="25.84" weight="0.5" build="0.5"  key="0028C80CC00022838B847B9BCACDB50E11FF879679942BB891A5FE077500B3D601A776130A95E458000000000000000000000000000000000000000067447005"  />
 <hair_tags>
  <hair_tag name ="髮型名稱"/>
 </hair_tags>
 <beard_tags>
  <beard_tag name ="鬍型名稱"/>
 </beard_tags>
</face>
````

## 技能 Skills

## 加成 feats

## 特徵 Traits

## 裝備 EquipmentSet

## XML資料結構
- NPCCharacters
  - NPCCharacter
    - face
      - face_key_template
      - BodyProperties
      - BodyPropertiesMax
      - beard_tags
        - beard_tag
      - hair_tags
        - hair_tag
    - skills
      - skill
    - feats
      - feat
    - Traits
      - Trait