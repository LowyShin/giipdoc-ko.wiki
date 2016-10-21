## 개요

KVS로 지정된 JSON데이터의 특정 값을 비교하여 일정 수준을 벗어나면 알람 또는 액션을 취하는 기능


## 사용법

* [Logical Server] 클릭
* [Logical Server] 리스트에서 라벨을 클릭
* [Logical Server] 상세 정보에서 중간 쯤에 [Trigger Management] 버튼을 클릭
* 아래와 같은 트리거 관리 페이지로 이동함

![alt text][Trigger Management]

* Key
 * 풀다운 메뉴
   * "lssn" (고정)
   * Logical Server를 의미함
 * 풀다운 메뉴
   * logical Server를 선택하면 선택된 Logical Server로 필터가 됨.
* Factor
 * Pull down menu
   * factor of KVS API
   * You may use for making category
 * [Filter] button
   * If you click button, show data of filtered by factor
* Trigger
 * Input box
   * Attribute
   * You may copy and paste field name from JSON data as below of data page
   * If you input 'giipLogDate' then you can check logging time
 * Pull down menu
   * You may select logic
 * Input box
   * You may input value for logic
 * [Filter] Button
   * If you click after fill above, Change to yellow color the lists.
* Action (Under construct)
 * pull down menu
   * You may select your own script
   * Script execute when triggered status.
* Mail
 * input box
   * If you fill your email address and check the check box, You can receive triggered status.
   * If you send sevral users, you need to make one mailing list and fill it.
 * Check box
   * Activate mail notification
* SMS (Activate when you contact to me)
 * Input box 
   * You may input Phone number
 * Check box
   * Activate SMS notification
* [Add Trigger] button
  * If you click this button, save trigger configuration
  * You may save same trigger configuration
  * You may save trigger configuration fit to your situation

You can see triggered data as graph, when you added trigger point
![alt text][Trigger Graph]

X : Checked date
Y : Attribute you select

[Trigger Management]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-TriggerAdd01.png "giip Trigger Management"

[Trigger Graph]: /LowyShin/giip/blob/gh-pages/images/ss/giip-SS-TriggerAdd01-Graph.png "giip Trigger Graph"

