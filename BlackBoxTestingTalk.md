---
public: true
title: Move fast while maintaining quality with black box testing (talk)
created: 2022-09-29
updates:
  - date: 2026-11-28
    description: Talk transcript added
---

# Move fast while maintaining quality with black box testing (talk)

:::lead
Some systems are hastily built → No automated tests → Code became tightly coupled → Code became difficult to test → Want to improve the code but afraid of improving due to fear that it might break because there are no automated tests. In this talk, I share some ideas on how I try to get out of this loop.
:::

::youtube[vbIWSwz8NxQ]

::cta[Read the timed transcript on Creatorsgarten]{href="https://creatorsgarten.org/videos/bkkjs17/blackbox"}

## References

### Introductions

- Somkiat Puisungnoen (2015), ["ขอโทษนะ !! ยังจะทดสอบแบบ Manual เป็นหลักกันอยู่อีกหรือ ?"](https://www.somkiat.cc/eventually-fail-with-manual-testing/)
- Charity Majors (2021), ["It is time to fulfill the promise of Continuous Delivery."](https://speakerdeck.com/charity/cd?slide=25)
- David Heinemeier Hansson (2014), ["Test-induced design damage."](https://dhh.dk/2014/test-induced-design-damage.html)

### Testing Pyramid vs Testing Trophy

- Mike Wacker (2015), ["Just Say No to More End-to-End Tests,"](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) Google Testing Blog.
- Kent C. Dodds (2018), ["The Testing Trophy"](https://twitter.com/kentcdodds/status/960723172591992832)

### More opinion on testing approaches

- Dave Farley (2022), ["Don't Do E2E Testing!"](https://www.youtube.com/watch?v=QFCHSEHgqFE) Continuous Delivery.
- Theo Browne (2022), ["Why I Don't Unit Test."](https://www.youtube.com/watch?v=ZGKGb109-I4)

### More testing pyramids

- Seb Rose (2020), ["Eviscerating the Test Automation Pyramid,"](https://cucumber.io/blog/bdd/eviscerating-the-test-automation-pyramid/) Cucumber Blog.
- Andrew Knight (2018), ["The Testing Pyramid,"](https://automationpanda.com/2018/08/01/the-testing-pyramid/) Automation Panda.
- Devesh Bajpai (2018), ["Agile Testing: Test Pyramid and BDD."](https://medium.com/@deveshbajpai_3123/agile-testing-test-pyramid-and-bdd-842a155d0337)

### Making things easy to test

- Example of service menu in arcade games: [[1]](https://cdn.betson.com/wp-content/uploads/wpallimport/files/redemption-service-manuals/pump-it-up-game-service-manual-andamiro-games.pdf), [[2]](https://piudev.info/manuals/InfinitySoftwareServiceManualFullr2.pdf)
- [Samsung's diagnostic menu](https://www.makeuseof.com/access-secret-diagnostic-menu-samsung-phone/)
- Kent C. Dodds (2020), ["Make your own DevTools."](https://kentcdodds.com/blog/make-your-own-dev-tools)
- [Bemuse's playground page](https://bemuse.ninja/?mode=playground) and [Bemuse Song Workshop's unit tests page.](https://song-workshop.bemuse.ninja/?test)

### Playwright

- [Playwright](https://playwright.dev/)
- [Playwright VS Code extension](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright)

### Testing in production

- Michael Bryzek (2017), ["Testing in Production - Quality Software Faster,"](https://www.youtube.com/watch?v=9C0efJkT0Hg) QCon San Francisco 2017.

## More resources

- [Dan Abramov's tweet on testing](https://twitter.com/dan_abramov/status/1470613745315594247?ref_src=twsrc%5Etfw)

## Related notes

- [Testing in production](TestingInProduction)

## Talk transcript in Thai language

### [00:00] เปิดรายการ

ก็เริ่มกันเลยดีกว่านะครับ สวัสดีครับผม ผมชื่อไทนะครับ ตอนนี้เป็น software engineer อยู่ที่ Eventpop อยู่ใต้ OPN ครับ สำหรับวันนี้ผมอยากจะมาแชร์แนวคิด วิธีที่ผมกำลังลองใช้อยู่กับ project ต่างๆ — ทั้ง project ส่วนตัวและ project ที่ทำงาน เพื่อให้ผมสามารถพัฒนาซอฟต์แวร์ได้อย่างรวดเร็วโดยยังคงคุณภาพอยู่

หัวข้อนี้เราจะ move fast ตามชื่อเลย เพราะว่า slide ผมเยอะ

ก่อนอื่นต้องขอบอกก่อนว่าเนื้อหาในหัวข้อนี้ส่วนมากจะเป็นความคิดส่วนตัวจากประสบการณ์ อาจจะไม่ได้มี fact มา back แบบแน่นๆ แล้วก็อาจจะมีช่องโหว่เต็มไปหมดเลย ฉะนั้นก็อย่าเพิ่งเชื่อ 100% เพราะพอผมเรียนรู้ ผมก็เปลี่ยนความคิดตัวเองไปเรื่อยๆ วันนี้ผมมองแบบนี้ เดือนหน้าผมอาจจะมองอีกแบบนึงก็ได้ แต่ว่าอย่างน้อยก็หวังว่าจะได้มุมมองอะไรสักอย่างกลับไปประยุกต์ใช้หรือกลับไปคิดเล่นกันต่อนะครับ

### [00:56] ปัญหา: ไม่กล้าแก้โค้ด

ที่ผมอยากมาพูดหัวข้อนี้เพราะว่าบางทีผมเข้าไปลองทำบาง project แล้วก็พบว่าผมไม่ค่อยกล้าแก้โค้ดเลยครับ ไม่ค่อยกล้าปรับปรุงโค้ดเลย แล้วความรู้สึกนั้นมันทำให้ผมรู้สึกว่าผมทำงานได้ช้า ซึ่งผมก็ไม่ค่อยชอบความรู้สึกนั้นเท่าไหร่

อย่างเคยมีรอบนึงที่มันมีระบบนึงจู่ๆ มันทำงานช้า คนที่เข้าเว็บผ่านมือถือรู้สึกว่าโปรแกรมมันทำงานกระตุก ผมก็เลยเข้าไป optimize ให้มันทำงานเร็วขึ้น (เป็น app React นะ)

ซึ่งเวลา optimize เนี่ย บางทีผมต้องรื้อโค้ดหลายส่วน ผมก็ทำเสร็จแล้วแหละ แต่ว่าไม่กล้า merge ไม่กล้าปล่อยขึ้น production เพราะผมกลัวว่าจะไปทำอะไรพัง ก็ต้องเสียเวลามา test feature ต่างๆ เพื่อให้เกิดความมั่นใจ ยิ่งถ้า project เริ่มใหญ่เนี่ย ก็ยิ่งใช้เวลาในการ test นานถึงจะมั่นใจได้

:::figure[[01:36] กราฟ "Manual Test is Unsustainable" — เส้น dev/test เทียบกับเส้น unsustainable growth ที่ชันขึ้นเรื่อยๆ ตามจำนวน iteration]{.framed}
![กราฟ Manual Test is Unsustainable](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c5-80c9-70f3-9e2c-37601c07b699-black-box-testing-talk/frame-0136.webp)
:::

### [01:43] Automated testing กับ feedback loop

ซึ่งสิ่งที่มันจะมาช่วยก็คือ automated testing ใช่ไหมครับ ทุกคนรู้ว่าควรเขียน automated test บางครั้งผมก็คุยกับ dev คนอื่นๆ ดูนะครับ ถามว่าเขียน test กันหรือเปล่า บางคนที่ทำงานใน startup ก็บอกว่าไม่มีเวลามาเขียน unit test เลย เพราะว่าต้องรีบปั่นของให้เสร็จทันเวลาเนาะ

แต่พอเขียนโค้ดแบบไม่มี unit test เนี่ย โค้ดมันก็มีโอกาสที่จะพันกันมั่วไปหมดใช่ไหม พอกลับมาเขียน unit test เพิ่มทีหลังแทบจะเขียนไม่ได้เลย ถ้าเราไม่รื้อโค้ดให้มันกลับมา test ได้ แต่พอจะรื้อโค้ดเราก็ไม่กล้ารื้อเพราะไม่มี test ใช่ไหม นอกจากไม่มี unit test แล้วเนี่ย พวก test ระดับสูงกว่า พวก API test, UI test ก็อาจจะไม่ได้เขียน

แล้วเวลาจะปล่อยของขึ้น production ทีนี้ทำยังไงนะครับ ถ้าไม่ปล่อยแบบ YOLO ไปเลย ก็อาจจะต้องไล่ทดสอบแบบ manual หรือไม่ก็โยนให้อีกทีมหนึ่งทำ เช่นทีม QA และถ้าโชคดีหน่อย ทีม QA ก็จะมาเขียน automated test ให้ แต่บางที automated test เนี่ยมันรันได้แค่บน environment QA เรามารันใน localhost มันก็รันไม่ได้ ฉะนั้นกว่าเราจะรู้ว่าที่เราแก้ไปมันทำอะไรพัง บางที feedback loop มันก็ช้าถ้าไม่มี automated test คอยช่วย

ซึ่งที่ผมเคยอ่านมาเนี่ย เขาบอกว่าทีมที่ high performing มากๆ เนี่ย feedback loop มันควรจะสั้น เขาบอกว่าทีมควรจะสามารถเอาโค้ดที่พัฒนาเสร็จขึ้น production ได้ภายในเวลาประมาณ 15 นาที อันนี้ก็กลายเป็นคำพูดว่า "[15 minutes or bust](https://speakerdeck.com/charity/cd?slide=25)" ซึ่งผมก็ค่อยๆ หาทางที่จะไปใกล้จุดนั้นมากขึ้นเรื่อยๆ

:::figure[[02:50] สไลด์อ้างอิงทอล์กของ Charity Majors — "You can spend your life chasing symptoms and pathologies… Or you can fix it at the source. Fifteen minutes or bust." จาก [It is time to fulfill the promise of CI/CD](https://speakerdeck.com/charity/cd?slide=25) (สไลด์ 25)]{.framed}
![สไลด์คำพูด Fifteen minutes or bust](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-1387-7825-a716-ba5bbc8bde9e-black-box-testing-talk/frame-0250.webp)
:::

## [03:25] TDD ต้องลงทุนมหาศาล

ถ้าเราอยู่ในทีมที่มี mindset เกี่ยวกับ TDD ว่าแบบไม่ว่ายังไง ไม่ว่าการเขียน test มันจะเป็นยังไง ยังไงเราก็ต้องมี test เพื่ออนาคตที่ยั่งยืน มันก็อาจจะไปถึงจุดนั้นง่ายหน่อย

:::figure[[03:12] บทสนทนาแชทกับ dev คนอื่นเรื่องการเพิ่ม filter search select box แล้วไม่ได้เขียน test]{.framed}
![บทสนทนาแชทเรื่องการเขียน test](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-16cf-778c-8df5-f9867c04653a-black-box-testing-talk/frame-0312.webp)
:::

แต่ว่าแค่การทำ TDD เนี่ย ผมว่ามันก็ต้องลงทุนมหาศาลเลยครับ ตั้งแต่เรื่องการศึกษาเลย ตั้งแต่สมัยที่เรียนมหาลัย เรื่อง test ผมก็ได้เรียนแค่ทฤษฎี แล้วก็ภาคปฏิบัติก็ได้ทำกับตัวอย่าง basicๆ

:::figure[[03:30] สไลด์ "Taught in curriculum" — ตัวอย่าง unit test พื้นฐานแบบ JUnit (EmpBusinessLogic, assertEquals) ที่เรียนในมหาลัย]{.framed}
![โค้ด JUnit ที่สอนในหลักสูตร](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-1bd4-7a21-9d26-1151bbb8d045-black-box-testing-talk/frame-0330.webp)
:::

พอต้องมาทดสอบโค้ดจริงๆ ก็พบว่า component นึง render component ย่อยอีกร้อยอัน ต้องเตรียม environment ให้ component มันสามารถรันใน test environment เราได้ หรือไม่ก็ต้องไปจัดการแก้ให้ component แต่ละตัวสามารถ mock ส่วนประกอบย่อยๆ ได้ เอาเป็นว่าไม่ว่าไปทางไหนมันก็เหนื่อยหมดเลยครับ ขนาดผมเขียน test เองยังเหนื่อยเลย จะชวนคนในทีมมาเขียนด้วยก็น่าจะยาก

แล้วมันก็ไม่ใช่ว่าเราเรียนแค่ชั่วโมงสองชั่วโมงจะเขียน test เป็นใช่ไหม ผมมองว่ามันเป็นศาสตร์และศิลป์เลยครับเรื่องการทำ TDD เนี่ย

:::figure[[04:05] Word cloud รวมศัพท์ในโลกของ testing — Unit/Integration/System/E2E Testing, Jest, Mocha, Cypress, Selenium, Hexagonal Architecture, Dependency Injection, Contract Testing ฯลฯ]{.framed}
![Word cloud ของศัพท์ testing](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-2318-785c-9530-f811f7d5919b-black-box-testing-talk/frame-0405.webp)
:::

ตอนที่ผมเริ่มทำนะ speed ผม drop มากๆ เลย เพราะต้องคอยคำนึงตลอดว่าไอ้นี่จะ test ยังไงดี แถมบางทีผมเขียน test ที่ไม่ดี มันกลับทำให้ผมช้าลงแทนที่จะเร็วขึ้น เพราะนอกจากมันจับ bug อะไรไม่ได้เลยจริงๆ แล้วเนี่ย มันยังทำให้เวลาผม refactor จะแก้โค้ดนิดแก้โค้ดหน่อยมันก็ fail จะต้องมาแก้ test ตามอะไรแบบเนี้ยครับ กว่าจะมาอยู่ในจุดที่รู้สึกว่าเขียน test แล้วทำให้เร็วขึ้นเนี่ย ก็ใช้เวลาเป็นปีครับ

ซึ่งก็นั่นแหละครับ บางทีมไม่มีทรัพยากรพอที่จะมาลงทุนกับเรื่องพวกนี้ บางทีผมเองก็ไม่มีเวลาเขียน unit test เหมือนกัน โดยเฉพาะงานที่มันรีบมากๆ มันก็เลยเหมือนว่าเราต้องเลือกเอาว่า ถ้าไม่ยอมลงทุนเรื่อง testing, CI/CD ก็ต้องอยู่กันแบบช้าๆ กลัวๆ จะทำอะไรทีก็ต้องรอ review รอ test รอ approve

### [05:00] ด่านต่อไป: framework และ trade-off

แต่ถึงแม้จะก้าวข้ามจุดนั้นมาได้ เราก็จะมาเจอด่านต่อไปครับ คือ framework

บางทีถ้าเราเขียนโค้ดตามท่ามาตรฐานปกติของ framework นะ มันได้ code ที่ unit test ไม่ได้ครับ ก็ต้องเปลี่ยนเป็น integration test แทน แล้วก็ต้องมาสร้าง environment สำหรับการ test หรือไม่ก็ต้อง refactor code ให้มัน unit test ง่ายขึ้น เช่นเอา hexagonal architecture มาใช้ แต่พอเอามาใช้เนี่ย จากเดิม code ที่อ่านง่ายๆ ตรงไปตรงมา เดิมมีแค่สอง class มี controller กับ model ก็แตกเป็นห้า class ครับ

:::figure[[05:18] จาก controller + model สอง class แตกเป็นห้า class — EmployeesController, Biz::Employee, CreateRunner, EmployeesRepository, Employee — ตัวอย่างจาก [Test-induced design damage](https://dhh.dk/2014/test-induced-design-damage.html) ของ DHH ([gist โค้ดต้นฉบับ](https://gist.github.com/dhh/4849a20d2ba89b34b201) ที่ลิงก์ไว้บนสไลด์)]{.framed}
![ไดอะแกรม 5 class หลังแยกแบบ hexagonal](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-2642-7b14-b67d-0c45062b1dcf-black-box-testing-talk/frame-0518.webp)
:::

ซึ่ง break ออกจาก pattern เดิมของ framework นั้น คนอื่นเข้ามาอ่านก็ไม่เข้าใจละ ต้องกระโดดไปกระโดดมาห้าไฟล์

แต่ว่าทุกอย่างเนี่ย unit test ได้หมดเลยนะ (แต่คุ้มหรือเปล่าไม่รู้นะครับ)

ก็เอาเป็นว่า trade-off มันเยอะมากครับ แล้วก็เกิดแนวคิดต่างๆ ที่มันขัดแย้งกันมากมาย

:::figure[[05:35] เปรียบเทียบ testing pyramid กับ testing trophy ที่เน้น integration — บนสไลด์ลิงก์อ้างอิง [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) (Google Testing Blog) และทวีต [The Testing Trophy](https://twitter.com/kentcdodds/status/960723172591992832) ของ Kent C. Dodds]{.framed}
![Testing pyramid เทียบกับ testing trophy](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-29a0-7352-b2c1-1ed5828cf94b-black-box-testing-talk/frame-0535.webp)
:::

- บ้างก็แนะนำ testing pyramid
- บ้างก็บอกว่า pyramid มัน out ไปแล้ว แนะนำ [testing trophy](https://twitter.com/kentcdodds/status/960723172591992832) แทน
- บ้างก็บอกว่า[การทำ end-to-end test เป็นไอเดียที่ไม่ค่อยดีเท่าไหร่](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) ก็ให้ระวัง
- บ้างก็บอกว่า unit test มันไม่ค่อยมีประโยชน์ ก็เลยไม่ค่อยเขียน

แต่อย่างน้อยก็จะดูเห็นด้วยกันหมดนะครับ ว่าการเขียน test เนี้ย มันเป็นเรื่องปวดหัวมากเลยครับ

:::figure[[05:40] คลิป YouTube ที่แนะนำสวนทางกัน — ["Don't Do E2E Testing!"](https://www.youtube.com/watch?v=QFCHSEHgqFE) (Continuous Delivery) และ ["Why I Don't Unit Test"](https://www.youtube.com/watch?v=ZGKGb109-I4) (Theo - ping.gg)]{.framed}
![หน้าปกวิดีโอ YouTube สองคลิปที่แย้งกัน](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-2ebe-76f3-bf84-14c6263395ee-black-box-testing-talk/frame-0540.webp)
:::

### [05:56] แนวคิดการพัฒนาและทดสอบของผม 2 ข้อ

สำหรับ session นี้ ผมก็จะมาพูดเกี่ยวกับแนวทางในการพัฒนาและทดสอบซอฟต์แวร์ที่ผมใช้อยู่ตอนนี้ สำหรับผมเนี่ย มีด้วยกันสองข้อ

- หนึ่งคือ **ทำซอฟต์แวร์ของเราให้มันเทสต์ง่ายๆ** ครับ เราลองสวมหมวก tester แล้วดูว่าตรงไหน ถ้าเรารู้สึกว่าตรงนั้นมันเทสต์ยาก เราก็ไปแก้ซอฟต์แวร์ของเราให้มันเทสต์ตรงนั้นง่ายขึ้น พอทำแบบนั้นแล้ว การเขียนเทสต์มันก็จะง่ายขึ้น แล้วพอเราไปถึงจุดที่การเขียน test เนี้ย มันง่ายกว่าการทดสอบด้วยมือ ผมก็เชื่อว่าคนจะเริ่มเขียน test กันเองนะครับ
- อย่างที่สองคือ **ถ้าเจอบั๊ก ก่อนแก้ ให้เขียน test ครอบก่อน**

คราวนี้ สิ่งที่มันตอบโจทย์ผมได้แบบมากๆ เลยเนี่ย มันกลับไม่ใช่การทำ unit test ครับ ผมพบว่ามันคือ black box testing

### [06:37] Black box testing คืออะไร

ปกติโปรแกรมของเราก็จะประกอบไปด้วยส่วนย่อยๆ ต่างๆ ใช่ไหมครับ พวก controller, component, utility อะไรต่างๆ การ test แบบ white box เนี่ย คือเราเอาส่วนประกอบย่อยๆ มาแยก test กันแบบแยกชิ้นใช่ไหมครับ

แต่การ test แบบ black box คือเราไม่สนใจเลยว่าข้างในมีอะไร เรา test จากข้างนอกอย่างเดียวเลย ถามว่าแบบนี้ไม่ยากเหรอ ก็กลับไปข้อหนึ่งครับ ก็ทำให้มัน test ง่ายนะครับ

### [06:57] Test pyramid และสิ่งที่ผมต้องการคือ confidence

เราไปดูที่ test pyramid กันก่อนนะครับ ซึ่งจริงๆ pyramid มันก็มีหลายเวอร์ชันมากครับ มาดูรูปนี้กันก่อน

:::figure[[07:02] Test pyramid เวอร์ชันต่างๆ จากหลายแหล่งวางเทียบกัน]{.framed}
![คอลลาจ test pyramid หลายเวอร์ชัน](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-3bd4-72b3-a229-d9666d86e3f1-black-box-testing-talk/frame-0702.webp)
:::

ส่วนมากเนี่ย black box test มันจะคลุมด้านบนของ pyramid คือพวก end-to-end test กับ integration test

ด้านบนของ pyramid เนี่ย มักจะถูกมองในแง่ลบ เพราะว่า

- มันทั้งช้า
- ทั้งพังง่าย (test flaky ง่าย)
- แล้วเวลาพังทีเราก็ไม่รู้ว่ามันพังที่จุดไหน เราก็ต้องไปคอยขุดโค้ด ไปคอย debug อีกที

ก็เลยกลายเป็นคำแนะนำว่าให้เขียนกันน้อยๆ แล้วก็ให้ไปทำ unit test เยอะๆ แทน

:::figure[[07:05] Test pyramid แบ่งชั้น Unit / Integration / End-to-End พร้อมเส้นแบ่ง Black Box / White Box และแกน Individual Test Size / Dev & Testing Cost — จาก [The Testing Pyramid](https://automationpanda.com/2018/08/01/the-testing-pyramid/) (Automation Panda) ที่ลิงก์ไว้บนสไลด์]{.framed}
![Test pyramid แบ่งชั้น Black Box / White Box](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-413b-73bf-84db-25b9aabfd289-black-box-testing-talk/frame-0705.webp)
:::

หลายครั้งก็กลายเป็นว่า developer ก็เขียนกันแต่ unit test แล้วไม่มี test ระดับ UI เลย

หรือถ้ายิ่งไปกว่านั้นหน่อย มี unit test แล้ว test ผ่านหมดนะ แต่พอ program พังบน production มันไม่มี log อะไรเลย เพราะว่าเชื่อ unit test กันจนเกินไป

:::figure[[07:13] สไลด์ "Ideal Software Testing Pyramid" — ชั้นล่าง Automated Unit Tests ไล่ขึ้นไปถึง Manual Session Based Testing ด้านบน พร้อมแกน Speed / Reliability / Point of Failure และ Confidence — บนสไลด์ลิงก์อ้างอิง [Agile Testing: Test Pyramid and BDD](https://medium.com/@deveshbajpai_3123/agile-testing-test-pyramid-and-bdd-842a155d0337) ของ Devesh Bajpai (Medium)]{.framed}
![สไลด์ Ideal Software Testing Pyramid](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-4422-7d38-9e27-e168232131f3-black-box-testing-talk/frame-0713.webp)
:::

ปัจจุบันเนี่ย เวลาที่ผมเข้าไปใน codebase แล้วพบว่ามันไม่มี test เดี๋ยวนี้สิ่งที่ผมพยายามทำ ก็ไม่ได้เริ่มจากการเขียน unit test อีกต่อไปครับ

เดี๋ยวนี้ผมจะลอง test จาก UI ลงไปก่อน ซึ่งบางคนเห็นผมทำแบบนี้ก็สงสัยว่าทำไมผมถึงเลือกไปท่านี้

คือแบบ unit test เนี้ย มันเร็วจริง มั่นคงจริง มันละเอียดจริง แต่มันไม่ใช่สิ่งที่ผมต้องการตอนนั้นครับ ที่ผมต้องการคือไอ้นี่ครับ "confidence" คือเราต้องการมั่นใจว่าแก้ code ไปแล้วมันไม่มีอะไรพังนะ

### [08:09] ตัวอย่างโค้ด: unit test เทียบกับ black box API test

เรามาดูตัวอย่างโค้ดกันดีกว่านะครับ เราเริ่มจาก unit test ก่อนแล้วกัน อันนี้เอามาจาก[เอกสาร Testing ของ NestJS](https://docs.nestjs.com/fundamentals/testing) นะครับ คือเวลาเราจะเขียน unit test ให้ NestJS เนี่ย ก่อนอื่นเราต้องรู้จักพวก API testing เช่นพวก createTestingModule ที่เป็นของที่เราต้องเรียนรู้เพิ่ม แล้วเราก็ต้องรู้ว่า controller ของเราไปเรียก service อะไรบ้าง เราจะได้ mock ได้ถูก method

:::figure[[08:20] Unit test ของ ScoreboardController — ต้องใช้ Test.createTestingModule (Extra testing API) และ mock service.findAll ให้ตรงกับ implementation]{.framed}
![โค้ด unit test ของ NestJS](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-4d24-7522-b76a-553eea59e797-black-box-testing-talk/frame-0820.webp)
:::

ซึ่งอันนี้เรายังไม่พูดถึงข้อดีข้อเสียของมันแล้วกัน มาเทียบกับ black box API test นะครับ อันนี้ผมยิง API เช็ค status แล้วก็เช็ค response แล้วก็จบแล้วครับ มันก็ดูง่ายกว่าเนอะ

:::figure[[08:40] Black box API test — request.get('/api/scoreboard') แล้วเช็ค status กับ JSON response เทียบกับ unit test ด้านบนที่ต้องรู้ implementation details และ mocking]{.framed}
![โค้ด black box API test](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-523c-70d7-a4ec-a8d3252a4eb1-black-box-testing-talk/frame-0840.webp)
:::

### [09:04] ทำให้แอปเทสต์ง่าย: seed API และ multi-tenant environment

แต่ถ้าใครที่ช่างสังเกตหน่อยก็จะเกิดคำถามว่า "อ้าว แบบนี้ ถ้าตอนแรก database เราเป็น database เปล่าๆ test ก็พังสิ" หรือ "ถ้าข้อมูลที่ใช้ใน test เนี่ย มันมีข้อมูลอื่นอยู่ด้วย ก็พังสิ ใช่ไหมครับ?"

ก็ใช่ครับ ก็ต้องแก้

วิธีที่ผมแก้คือผมเปิด API เพิ่มครับ เอาไว้เตรียมข้อมูลใน database พอเรายิง API เนี่ย database ก็จะมีข้อมูลที่พร้อม test

:::figure[[09:10] เพิ่ม Test data seed API — request.post('/api/_test/seed/scoreboard') เพื่อเตรียมข้อมูลก่อนเทสต์]{.framed}
![โค้ด test data seed API](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-5774-7062-b460-381b7aab69dd-black-box-testing-talk/frame-0910.webp)
:::

คราวนี้ถ้าใครช่างสังเกตอีกหน่อย ก็จะแย้งมาว่า "อ้าว แบบนี้เวลาเรายิง API ที ข้อมูลเก่าก็หายหมดเลยสิ" หรือ "ถ้า API มันไม่เคลียร์ข้อมูล ข้อมูลต่างๆ มันก็ปนกันหมดเลยดิ ใช่ไหม? ถ้า run หลายๆ test พร้อมกันมันก็ชนกันพังเลย"

ซึ่งใช่ครับ ก็ต้องแก้เหมือนกัน

ผมแก้โดยการทำให้ระบบของผมรองรับได้หลายๆ environment ใน instance เดียว โดยแต่ละ environment เนี่ยมันก็จะแยกจากกัน ก็คือระบบก็จะเป็น "multi-tenant"

ตอนที่ยิง API เนี่ย ตัว API มันก็จะสร้าง environment ขึ้นมา แล้วก็เราก็เอา environment id เนี่ยไปใช้ใน test

:::figure[[09:45] เทสต์แบบ Multi-tenant — รับ environmentId จาก seed API แล้วใช้กับ request.get('/api/scoreboard?env=${environmentId}')]{.framed}
![โค้ดเทสต์แบบ multi-tenant](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-5a54-710f-be14-29e3b64901e4-black-box-testing-talk/frame-0945.webp)
:::

ทีนี้ test ทุกข้อก็จะมี environment ของตัวเอง ทำให้ข้อมูลไม่ยุ่งกับข้อมูลอื่นๆ นอกจากนี้มันก็จะทำให้เราสามารถ run test หลายๆ test พร้อมกันได้ด้วย

เนี่ยครับ ถ้าเราทำให้แอปของเรา test ง่าย มันก็น่าจะเขียน test ได้ง่ายขึ้นครับ

### [10:00] สวมหมวก tester ระหว่าง dev

ผมมักจะได้ยินเขาพูดกันว่า UI test หรือ end-to-end test เนี่ย เป็นอะไรที่เขียนยาก ซึ่งมันก็ถูกครับ

ถ้าเราไม่แก้แอปของเราให้มันเทสต์ง่าย การเทสต์ก็ย่อมเป็นเรื่องยาก ยิ่งถ้าคนเขียนแอปกับคนเขียนเทสต์เป็นคนละคน หรือว่าอยู่กันคนละทีม หรือว่าอยู่กันคนละบริษัท แล้วไม่ยอมมาซิงค์กันดีๆ มันก็จะค่อนข้างยากนิดนึง

แต่ถ้าระหว่างที่เรา dev อยู่ เราสวมหมวก tester ไปด้วย หรือทำงานใกล้ชิดกับคนที่ทำพวก testing หรือ QA มันก็จะง่ายกันทั้งสองฝั่งนะครับ อย่างบางที่ผมเห็นว่า QA กับ dev นั่ง pair programming กันแบบเป็นเรื่องปกติเลยนะครับ

### [10:29] แรงบันดาลใจจากตู้เกมและโทรศัพท์

หรืออย่างในวงการอื่นนะครับ อย่างตู้เกม ถ้าเราเอากุญแจไปไขตรงที่หยอดเหรียญ ข้างหลังมันก็จะมีปุ่ม service พอกดไปแล้วเราก็จะเจอพวก test menu ต่างๆ ก็ทำให้ทดสอบอะไรต่างๆ ง่าย ไม่ต้องขนตู้กลับมาที่โรงงานแล้วมาแก้ใหม่นะ

:::figure[[10:35] SERVICE MENU ของตู้เกม — เมนูวินิจฉัย เช่น TEST INPUT, STATISTICS ฯลฯ ที่ช่างกดเข้าได้จากปุ่ม service หลังตู้]{.framed}
![Service menu ของตู้เกม](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-5f97-7015-a263-48ff31dea8aa-black-box-testing-talk/frame-1035.webp)
:::

หรือพวกโทรศัพท์หลายๆ รุ่นมันก็จะมีเบอร์ลับอยู่ พอเรากดเบอร์นี้ไปเราก็จะเจอ test menu

:::figure[[10:46] หน้า engineering/test mode ของมือถือที่เข้าผ่านเบอร์ลับ — ตารางทดสอบ RECEIVER, VIBRATION, MEGA CAM, SENSOR, TOUCH, SPEAKER ฯลฯ]{.framed}
![หน้าจอ test menu ของมือถือ Android](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-64d9-7a75-8b08-387e47fe4127-black-box-testing-talk/frame-1046.webp)
:::

### [10:48] ใส่ dev/testing tools เข้าไปในแอป

ซึ่งเราก็ทำแบบเดียวกันกับแอปเราได้ ก็คือเราสามารถใส่พวก developer tool หรือ testing tool เข้าไปในแอปของเรา (mobile app ก็ทำได้เหมือนกันนะ) แล้วก็ใส่พวก test page, test endpoint ต่างๆ เข้าไป แล้วก็อย่าลืมป้องกัน endpoint พวกนั้นดีๆ นะครับ

:::figure[[10:52] ตัวอย่าง test menu / test tools ที่ฝังไว้ในแอป — หน้าจัดการ test data, Manage Test Files, Reset App และ URL สำหรับเทสต์แบบ multi-tenancy]{.framed}
![หน้า test menu ลับในแอป](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-69fe-75d5-935a-61f602ec61fb-black-box-testing-talk/frame-1052.webp)
:::

อย่างในแอปที่ผม develop บางทีผมก็ใส่ test menu เข้าไปเป็นหน้าลับอยู่ในแอป ทำให้ผมสามารถทดสอบ component ส่วนต่างๆ ได้โดยที่ไม่ต้องเปิด Storybook แยกอีก process นึง

แล้วก็อย่างอันนี้ผมทำเป็นเกมนะ เกมผมก็ใส่เพิ่มอีกหน้านึงเข้าไปที่พอกดเข้าไปแล้วมันจะขึ้นหน้า resource ทันที แล้วก็ทำให้สามารถ develop หน้านั้นได้โดยไม่ต้องเล่นเกมเองใหม่ทุกรอบ ซึ่งหน้านี้มันก็ connect กับ backend จริงๆ แต่ว่าก็จะเป็น test environment นะครับ

:::figure[[11:03] Bemuse Playground — หน้า playground ในเกม (badges, icons ฯลฯ) ที่ต่อกับ backend จริงใน test environment เปิดดู component ได้โดยไม่ต้องเล่นเกมใหม่ทุกรอบ]{.framed}
![Bemuse Playground](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-6cfa-7964-bdca-4302695ce4a6-black-box-testing-talk/frame-1103.webp)
:::

นอกจากนี้ผมก็มี route ที่เอาไว้ run unit test ใส่เข้าไปในแอปด้วย ก็ทำให้ผมสามารถรัน unit test ได้โดยไม่ต้องรันอีก command เพิ่มนะครับ

ปัจจุบันผมก็ยังเขียน unit test อยู่นะ แต่ผมก็จะเขียนเฉพาะกับพวกชิ้นส่วนที่มันอยู่ได้ด้วยตัวของมันเอง และสามารถเทสต์ได้โดยที่ไม่ต้องไป mock ไป stub ชาวบ้านเขาครับ ผมเลิกพยายามที่จะ unit test มันทุกอย่างแล้วนะครับ

### [11:54] เอาเครื่องมือเทสต์มาไว้ใกล้มือ: Playwright

และอีกอย่างหนึ่งที่ผมอยากจะแนะนำมากๆ ก็คือ พยายามให้เครื่องมือการเทสต์มันอยู่ใกล้ๆ มือเราเข้าไว้ เราจะได้เรียกใช้ง่ายๆ ซึ่งสิ่งที่ตอบโจทย์ผมมากๆ คือ Playwright นะครับ

อันนี้เดี๋ยวผมโชว์ตัวอย่างให้ดูนะครับ ผมลง [extension Playwright](https://playwright.dev/docs/getting-started-vscode) ไว้นะครับ

ด้านขวาผมก็เขียนโค้ดตามปกติเลย ส่วนด้านซ้ายมันจะมีรายชื่อเทสต์ต่างๆ พอผมกดรันเทสต์มันก็จะเปิด browser แล้วก็รันเทสต์ทุกข้อเลย แล้วก็เทสต์มันก็ควรจะรันเร็วๆ นะครับ

:::figure[[12:05] VS Code + Playwright extension — โค้ดเทสต์ทางขวา รายชื่อเทสต์ทางซ้าย กดรันแล้วเปิด browser รันเทสต์ได้ทันทีโดยไม่ต้องเปิด terminal แยก]{.framed}
![VS Code กับ Playwright extension](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-7035-7565-b2cf-ee477c00d2e3-black-box-testing-talk/frame-1205.webp)
:::

โอเค คราวนี้มันก็ค่อนข้างเร็ว แต่ว่า Playwright ถ้าเรากด show browser ออกนะ แล้วกดรันเทสต์อีกที Playwright มันจะรันเทสต์หลายๆ ข้อพร้อมๆ กันครับ

ก็จริงอยู่ที่การเทสต์ระดับ UI มันช้ากว่า unit test แต่ว่าเราสามารถ scale มันได้ ถ้าระบบของเราอนุญาตให้สามารถเทสต์หลายๆ ข้อพร้อมกันได้ แค่นี้ผมก็ไม่ต้องเปิด terminal หลายๆ อันแล้วนะครับ

:::figure[[12:42] เหลือแค่ npm run dev — ส่วน npx start-storybook, npx cypress open, npm run test ถูกขีดฆ่าทิ้ง เพราะรวมเข้ามาใน workflow เดียวแล้ว]{.framed}
![สไลด์ npm run dev คำสั่งเดียว](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-7341-738b-a510-b0ccbc148dfd-black-box-testing-talk/frame-1242.webp)
:::

### [12:44] เคสจริง: บั๊ก service worker — เขียนเทสต์ครอบก่อนแก้

คราวนี้มาดูตัวอย่างจากโปรเจกต์จริงๆ ดีกว่านะครับ อันนี้มีคนส่ง bug report มาครับ บอกว่ามีหน้าเว็บหนึ่งที่พอกดเข้าไปแล้วเข้าไม่ได้ ผมกดเข้าไปดู พังจริงด้วย

:::figure[[12:52] บั๊กที่รายงานเข้ามา — เปิดหน้า /project/docs/workflows.html แล้วขึ้น "This site can't be reached" (ERR_FAILED)]{.framed}
![หน้าเว็บ error ที่ผู้ใช้รายงาน](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-761a-7c8f-b9bc-6a229d06cade-black-box-testing-talk/frame-1252.webp)
:::

ก็ตามข้อสองนะครับ "ถ้าเจอบั๊กให้เขียนเทสต์ครอบก่อนแล้วค่อยแก้"

ผมลองไป debug ดูนะ ผมก็พบว่า service worker ของผมมันมีบั๊ก แล้วทีนี้ผมก็ไม่รู้เหมือนกันว่าถ้าผมจะเขียน unit test ครอบ service worker จะทำยังไง จะ import มายังไง แล้วจะเทสต์ behavior มันยังไง

แต่ถ้าให้ผมเขียนเทสต์แบบ Playwright ผมเขียนได้ทันทีเลยครับ

- หนึ่ง ไปที่หน้าแรก
- สอง รอจนกว่า service worker มันจะ activate
- สาม ไปหน้าที่มีปัญหา
- สี่ เช็คว่าหน้านั้นต้องโหลดขึ้น

:::figure[[13:25] เทสต์ 'loading with service worker' ใน Playwright — เขียนครอบบั๊กได้ทันทีโดยไม่ต้องรู้วิธี import หรือ mock service worker]{.framed}
![โค้ด Playwright เทสต์ครอบบั๊ก service worker](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-790a-7cf6-a6de-acb0139d9612-black-box-testing-talk/frame-1325.webp)
:::

อันนี้ผมก็ลองรันเทสต์ดูนะครับ

- ก่อนแก้มันควรจะ fail… อันนี้ครับคือเทสต์ fail ขึ้นสีแดงเลย
- ส่วนหลังจากที่ผมแก้ ผมก็กดรันดูอีกที… นี่ครับเทสต์ผ่านแล้วนะครับ

ฉะนั้นเวลาเราเจอบั๊ก แล้วถ้าเราสามารถเขียนเทสต์ครอบได้เกือบทุกครั้ง ผมถือว่าเราอยู่ในจุดที่ดีมากๆ เลย โดยที่แทบไม่ต้องสนเรื่อง code coverage ด้วยซ้ำ

ยิ่งถ้าเรามองว่า feature ที่เรายังไม่มีเป็นบั๊ก ทุกครั้งที่เรา implement feature ใหม่ เราก็จะมีเทสต์มาครอบอย่างน้อยหนึ่งอันนะครับ

### [13:55] ผลลัพธ์: ย้ายจาก Nuxt ไป Next ได้อย่างไม่ยั้งมือ

ซึ่งสิ่งที่มันช่วยให้ผมทำได้ก็คือ มันทำให้ผมมีความมั่นใจมากขึ้น แล้วทำให้ผมสามารถปรับปรุงซอฟต์แวร์ได้อย่างไม่ยั้งมือเลยครับ

อันนี้ตัวอย่างนะครับ PR นี้ผมย้ายโปรเจกต์จาก Nuxt.js ไปเป็น Next.js — โปรแกรม UI เหมือนเดิมเลยครับ ต่างกันแค่นิดเดียว: เดิม component ทั้งหมดเขียนด้วย Vue, ตอนนี้เขียนด้วย React

ที่ผมทำแบบนี้ได้เพราะว่าผมมี UI test ทั้งนั้นเลย ส่วนพวกเทสต์ระดับ component ถ้าไม่โยนทิ้งก็ต้องเขียนใหม่หมดใช่ไหม เพราะมันเปลี่ยน framework นะครับ

:::figure[[14:28] Diff ของ PR ที่ย้ายโปรเจกต์จาก Nuxt.js (Vue) ไปเป็น Next.js (React) — UI เทสต์เดิมยังใช้ครอบได้อยู่]{.framed}
![PR diff ย้าย Nuxt เป็น Next](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-7bee-79e0-bd3d-6cd1b093eead-black-box-testing-talk/frame-1428.webp)
:::

### [14:35] ออกแบบระบบให้เป็น multi-tenant

อีกเรื่องหนึ่งที่ผมคิดว่าทำให้ระบบมันเทสต์ได้ง่าย คือการออกแบบให้ service ของเราเป็น multi-tenant

นอกจากทำให้มันเทสต์ง่ายแล้ว มันยังช่วยลดปัญหาเวลาเราต้องเทสต์ข้าม service ด้วย เพราะว่าถ้ามันไม่เป็น multi-tenant เวลาเราจะทดสอบที เราก็ต้อง deploy ทั้ง cluster ทุก service เข้าไปบน environment หนึ่งถึงจะเทสต์ด้วยกันได้

แต่พอ service เราเป็น tenant แยก environment กันได้แล้ว เราสามารถมองว่า state ของแต่ละ service ถือว่าเป็น private คนอื่นห้ามมายุ่ง ถ้าจะเทสเนี่ย ไปเทสกับ staging environment ของ service ที่รันอยู่บน production แทนนะครับ

อีกอย่างนึงเนี่ย คือถ้าไม่มี multi-tenancy การที่จะรันเทสพร้อมๆ กันได้เป็นเรื่องยาก เพราะผมเห็นบ่อยมากในหลายๆ โปรเจกต์ เวลาจะรันเทสแต่ละข้อเราต้องเคลียร์ database ก่อน แล้วมันเลยทำให้เรารันเทสหลายๆ อันพร้อมกันไม่ได้ครับ แต่ถ้าระบบเราเป็น multi-tenancy เราสามารถให้เทสแต่ละข้อเนี่ยมี environment ของตัวเอง แล้วก็เอาเทสแต่ละตัวเนี่ยให้มันรันพร้อมๆ กัน แล้วเราค่อยไปเคลียร์ test data ทิ้งจาก database ตอนท้ายสุดนะครับ

### [15:36] ขั้นถัดไป: Testing in production

ซึ่งขั้นถัดไปนะครับ ก็คือเราอาจจะเอาเทสที่เราเขียนเนี่ย ไปรันบน production ได้ด้วย คือสิ่งที่มันน่ากลัวกว่า "It works on my machine" นะครับ คือ "It works on staging" นะครับ แล้วไปพังบน production

คือคุณ Michael Bryzek นะครับ พูดในหัวข้อ [Testing in Production](https://www.infoq.com/presentations/testing-software-production/) ว่า บริษัทที่เขาทำอยู่เนี่ย เขาเลิกใช้ staging ไปแล้ว เพราะเขาพบว่ามันสิ้นเปลืองมาก ก็เลยไปเทสบน production แทน

เขาก็ยกตัวอย่างว่าตลอดทั้งวันเนี่ย จะมีบอทคอยไปซื้อสินค้าจากร้านค้าจริงๆ เลย เสร็จแล้วเขาก็ใส่โค้ดเพิ่มเข้าไป 3 บรรทัดเท่านั้น ว่าถ้าคนที่ซื้อเป็น test user อีเมลลงท้ายด้วยไอ้เนี่ย ก็ถือว่าเป็น test user นะ แล้วก็ให้ cancel order ทิ้ง อันนี้ก็เป็นตัวอย่างหนึ่งของการเทส in production แบบมีระบบนะครับ

:::figure[[16:20] สไลด์อ้างอิง Michael Bryzek (2017). "Testing in Production - Quality Software Faster." QCon San Francisco 2017 — บนสไลด์เปิดวิดีโอจาก [YouTube (InfoQ)](https://www.youtube.com/watch?v=9C0efJkT0Hg)]{.framed}
![สไลด์อ้างอิงทอล์กของ Michael Bryzek](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-81f8-7e05-a1d7-3a09b61f170e-black-box-testing-talk/frame-1620.webp)
:::

### [16:21] ข้อควรระวัง: อย่าใช้ waitForTimeout / sleep

สำหรับคนที่อยากจะลองเขียนพวก black box test เนี่ย ผมก็อยากจะฝากไว้อย่างนึงว่า อย่าใช้พวก waitForTimeout หรือ sleep หรือ delay นะครับ

เพราะว่าข้อยกเว้นเนี่ยมันน้อยมาก คือไม่ว่าเราจะสั่งให้มันรอกี่วิเนี่ย ไอ้ตัวเลขนั้นน่ะ ถ้ามันไม่น้อยไปมันก็เยอะไปเสมอ เยอะไปเราก็รอฟรี น้อยไปเทสเราก็พังเนาะ ให้เปลี่ยนมาใช้วิธีเช็คซ้ำๆ ว่าเทสของเราพร้อมรันต่อหรือยังนะครับ แล้วก็ถ้ามันไม่มีตัวให้เช็ค ก็ข้อหนึ่งนะ เรากลับไปแก้แอปของเราให้มันเช็คได้นะครับ

:::figure[[16:51] สไลด์ "DO NOT USE waitForTimeout() / cy.wait() / sleep / delay — TRY expect.poll / cy.(...).should / p-wait-for"]{.framed}
![สไลด์ DO NOT USE waitForTimeout](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-84d6-73cc-bd27-d946d70b79e2-black-box-testing-talk/frame-1651.webp)
:::

### [16:51] สรุป

ก็โอเค ผมหมดเวลาแล้ว ก็อยากจะฝากไว้ว่าปัจจุบันเนี่ย เครื่องมือในการทำ black box testing เดี๋ยวนี้มันก็ดีขึ้นมากๆ ครับ แล้วก็การ debug UI test เนี่ย ในหลายๆ เคสมันไม่ยากเท่าเมื่อก่อนแล้ว แล้วถ้าเรารันเทสแบบ black box แล้วมัน debug ยากเนี่ย ผมก็มองว่ามันก็เป็นปัญหาของแอปเรานะ แอปเราควรจะ debug ง่ายๆ ด้วย แล้วก็กลับไปแก้แอปเรา

ฉะนั้นผมก็ฝากไว้ละกันนะครับ

ข้อหนึ่งนะครับ ทำซอฟต์แวร์ให้มันเทสได้ง่ายๆ โดยเฉพาะอย่างยิ่งถ้างานของเรามีหลาย service ก็อยากจะแนะนำว่าให้แต่ละ service เนี่ย สามารถเทสได้โดยไม่ต้องเชื่อมกับ service อื่นนะครับ อันนี้ผมเลยใช้คำว่า black box testing นะ ไม่ได้ใช้คำว่า end-to-end นะครับ

:::figure[[17:11] สไลด์สรุปข้อ 1 — "Make your software easy-to-test. Then you can easily create tests for it. Then people want to write tests on their own."]{.framed}
![สไลด์สรุปข้อ 1](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-88bd-76c2-8b4d-ede03c913a58-black-box-testing-talk/frame-1711.webp)
:::

แล้วก็อย่างที่สองเนี่ย ถ้าเจอบั๊กก็ให้ครอบด้วยเทสก่อนที่จะซ่อมนะครับ

:::figure[[17:35] สไลด์สรุปข้อ 2 — "If you encounter a bug, cover it with a test before fixing it."]{.framed}
![สไลด์สรุปข้อ 2](https://pub-518590f379d4447bbdef28add7ec3c92.r2.dev/uploads/2026/11/23/01a206c6-8ded-7881-ba13-70399c87aba6-black-box-testing-talk/frame-1735.webp)
:::

ก็หวังว่าเนื้อหาในวันนี้นะครับ หวังว่าจะมีไอเดียอะไรที่น่าสนใจ แล้วเอาลองไปคิดเล่นกันต่อนะครับ ก็สำหรับวันนี้ก็ขอบคุณมากครับ