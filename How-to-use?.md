Welcome to the ICToastMessage wiki!

This utility written in **SwiftUI**.
To integrate in your project just import **ICToastMessage.swift** file, And that is it.
In demo project you can find it under source (source/ICToastMessage.swift) folder.

**Usage:**

First perquisite or recommendation is that parent on which you are presenting the toast should have frame equal to the screen, Otherwise hidden toast may appear on screen. To solve it you can adjust the `initialInvisibleYOffset` property.

<img width="1107" alt="Screenshot 2023-07-14 at 6 31 15 PM" src="https://github.com/indrajitv/ICToastMessage/assets/11582829/afc680cf-1c38-4b05-9e66-d7528221a2e3">

Pass the [Binding](https://developer.apple.com/documentation/swiftui/binding) variable with default value false and make it true whenever you wish to show toast! 

![First](https://github.com/indrajitv/ICToastMessage/assets/11582829/b92f7e29-c774-4172-8584-eec1eaecde9d)

<br>
<br>
<br>

You can change the direction from which toast is being presented to the screen:<br>
It supports 6 direction, You can pass you configuration as a parameter.
<br>
_Default on is bottom - center._
<br>
<br>
<img width="1041" alt="Screenshot 2023-07-14 at 7 14 07 PM" src="https://github.com/indrajitv/ICToastMessage/assets/11582829/c80bbbaa-97bb-48da-bd30-f2de2d028355">
<br><br>
![ ](https://github.com/indrajitv/ICToastMessage/assets/11582829/f5a12a45-20ff-4fb9-803f-2c13011b1f87)
<br><br><br>
Change presenting animation with config parameter.
<br>Less the damping more the spring like animation.
<br>
<img width="995" alt="Screenshot 2023-07-14 at 7 19 23 PM" src="https://github.com/indrajitv/ICToastMessage/assets/11582829/2665c508-6cfe-4dfd-b166-3f7d139ccad6">
<br>
![Simulator Screen Recording - iPhone 14 Pro - 2023-07-14 at 18 34 29](https://github.com/indrajitv/ICToastMessage/assets/11582829/c374a8fc-6682-44cd-89d2-d079a6c116ab)
<br><br>
Type 3 animation is hiding and showing opecity.
<br>
<img width="1025" alt="Screenshot 2023-07-14 at 7 22 06 PM" src="https://github.com/indrajitv/ICToastMessage/assets/11582829/1c3dab33-9ada-4d9d-9fac-ccdb947402db">
<br><br>
![Simulator Screen Recording - iPhone 14 Pro - 2023-07-14 at 19 23 17](https://github.com/indrajitv/ICToastMessage/assets/11582829/7a4d864b-09c1-49be-a51e-d22dedf18fd6)
<br><br><br><br>

You can set the buttons and observe its actions.
<br><br>
<img width="992" alt="Screenshot 2023-07-14 at 7 25 14 PM" src="https://github.com/indrajitv/ICToastMessage/assets/11582829/91b2d234-824a-458b-9645-dabd116a1565">
<br><br>
![Simulator Screen Recording - iPhone 14 Pro - 2023-07-14 at 18 40 42](https://github.com/indrajitv/ICToastMessage/assets/11582829/7bb30043-0964-4fea-ba8e-f7b196f69d97)
<br><br>
There can be multiple buttons & you can set image as a button.
<br><br>
<img width="1069" alt="Screenshot 2023-07-14 at 7 27 16 PM" src="https://github.com/indrajitv/ICToastMessage/assets/11582829/4568c61c-d4c5-453f-a521-7429baabc685">
<br><br>

![Simulator Screen Recording - iPhone 14 Pro - 2023-07-14 at 18 45 01](https://github.com/indrajitv/ICToastMessage/assets/11582829/abc70fbf-483a-4683-ada4-9b51723db4f5)


<br><br><br>
You can configure the toast by changing the given parameters in config.

` var body: some View {
        VStack {
            Button("Show") {
                self.show = true
            }
        }
        .padding()
        .frame(maxWidth: .infinity, maxHeight: .infinity)
        .setToastMessage(show: $show,
                         text: "Lorem Ipsum is simply dummy text of the printing and typesetting industry.",
                         buttons: [.withTitle(title: "Setting", onTap: didTapSettingButton)],
                         config: .init(type: .type1,
                                       autoHideTime: 3,
                                       hideOnButtonClick: true,
                                       tapOnToHide: true,
                                       backgroundColor: .blue,
                                       contentTextColor: .white,
                                       buttonTextColor: .white,
                                       textFont: .title2,
                                       buttonFont: .title,
                                       presentingAlignment: .bottom,
                                       cornerRadius: 6,
                                       initialInvisibleYOffset: 500,
                                       visibleYOffset: 30))
    }`