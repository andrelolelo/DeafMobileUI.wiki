# Why a Guide Focused on Deaf Users?
# What This Guide Does (and Doesn't) Cover

# DeafMobileUI: A design guide for mobile interfaces centered on Deaf users: A resource for developers

## 1. Sign Language
Since this guide specifically targets Deaf users whose natural language is Sign Language (SL), it is essential to incorporate their primary language within the application. This approach enables users to access information that is typically presented only in oral or written form, thereby improving comprehension and overall accessibility. It is important to emphasize that Sign Language (SL) is the medium, while the goal is effective communication. For this reason, SL representation should not be limited to videos; it can also include textual formats such as SignWriting notation.

<img width="876" height="599" alt="Guideline1" src="https://github.com/user-attachments/assets/2c3cbe87-44fe-4fbd-b31a-f19c1235923e" />

**Key Findings:**
* _SL integration:_ Sign Language must be incorporated into the application, either through video or textual representation.
* _Community involvement:_ Participation of the Deaf community is essential throughout the development process.
* _Communication tools:_ Videos and written notation are tools designed to facilitate effective communication.
* _Visual presentation:_ SL content should be delivered via visual elements such as dialog boxes, modal windows, or pop-up interfaces—especially when using video.

## 2. Vibrating alerts
One of the most prominent features of mobile devices is their capacity to vibrate. Vibrating actuators provide an effective alternative for Deaf and hard of hearing users, helping them stay aware of important events happening around them.

It is recommended to incorporate vibration alerts as an alternative to sound, especially to notify users of key actions or events within the application. This type of sensory feedback can significantly enhance accessibility and overall user experience. Figure 2 shows an implementation where a vibration is triggered  to transmit feedback to the user.

<img width="1061" height="713" alt="Guideline2" src="https://github.com/user-attachments/assets/c5083465-f37e-48d9-b6a5-f3458ba090af" />

**💡 Key takeaway:**
* _Vibrating alerts:_ Use vibrating alerts as an alternative to auditory cues.
* _Sensory feedback:_ Implement vibration to provide users with sensory feedback about system responses.
* _Multimodal feedback:_ Combine vibration with visual indicators to enhance feedback and improve user awareness.

## 3. Videos
Visual-gestural communication is most effectively delivered through video. For Deaf users, video serves as a communicative, informative, and explanatory medium that does not rely on audio or written text. Below is a summary of key recommendations for recording Sign Language (SL) videos, based on the work of Veinberg (2019):

* ✅ Ensure sufficient contrast between the interpreter’s clothing and their skin tone.
* 💡 Use uniform lighting to avoid shadows that could interfere with visibility.
* 🎥 Position the camera so the interpreter maintains direct eye contact with the viewer.
* 📱 Place the video based on the app's layout and interface elements. A 4:3 or 1:1 aspect ratio is recommended, occupying at least one-third of the screen.
* ✍️ If spoken language is included, videos must include subtitles to ensure accessibility (see Fig. 3).

<img width="894" height="557" alt="Guideline3" src="https://github.com/user-attachments/assets/e82d7570-db3e-433e-81f2-6bb23b326bdf" />

**Key takeaway:**
* _Videos as medium:_ Videos should serve as a communicative, informative, and explanatory tool for Deaf users.
* _Subtitles:_ Videos with audio must include subtitles that users can toggle on or off, catering especially to Deaf users with literacy proficiency.
* _Reinforcing content:_ Videos enable Deaf users to receive information that reinforces the textual content presented within the application.

## 4. Text
Due to language barriers, many Deaf individuals may have lower levels of literacy in written languages. Therefore, it is essential to use short, clear, and objective sentences throughout the user interface.

From a design standpoint, special attention should be given to typography and font size to improve readability and user comfort.
* ✍️ Prefer Sans Serif typefaces, as they tend to be cleaner and easier to read on screens.
* 🔍 Ensure that font size is sufficiently large and scalable to accommodate a variety of users.

According to Lupton (2014), several key principles should be considered when designing with typography:

* 🖥️ Use a font family designed for screen display to enhance readability on mobile devices.
* 🔠 Apply typographic hierarchy by assigning clear and distinct sizes to titles and subtitles within the application.
* 🔤 Limit the number of font families to a maximum of two or three to maintain visual coherence and prevent distraction.
* 📏 Avoid overcrowding the interface with large blocks or long lines of text to support readability and reduce cognitive overload.
* ⚫ Use black text for long passages to enhance contrast, improve legibility, and reduce eye strain.

While simplified language is essential for accessibility, it's also important to recognize that some Deaf users may have higher levels of literacy. Therefore, the inclusion of written information should not be neglected in the interface. Figure 4 shows an example of effective text layout within a mobile interface.

<img width="894" height="557" alt="Guideline4" src="https://github.com/user-attachments/assets/41f0e93d-f83b-4d01-af1b-a3f4b765cc55" />

**Key Findings:**
* _Avoid long texts:_ Avoid placing long texts in the application interface.
* _Be concise:_ Write concise and objective sentences or instructions.
* _Plain language:_ Preferably use plain language to ensure clarity.
* _Typography principles:_ Apply typography principles and related best practices.
* _Sans Serif fonts:_ Use Sans Serif fonts for better readability.
* _Choose appropriate font size:_ Select an appropriate font size to enhance readability.

## 5. Plain language
Plain language is a simple and effective writing style that facilitates easy comprehension. Text written in plain language should be:
* Clear and coherent.
* Well-structured.
* Focused on conveying one idea per sentence.
* Free of technical terms or linguistic jargon.

Using plain language in the user interface allows Deaf users to:
* 📍 Quickly find necessary information
* 🧭 Understand instructions
* 🧠 Grasp the application's content more effectively
* 🖼️ Figure X shows a layout example combining text with a pictorial representation.

Figure 5 shows a layout example combining text with a pictorial representation.

<img width="685" height="557" alt="Guideline5" src="https://github.com/user-attachments/assets/e0e92f33-721f-4a31-b764-3d09011cc0f2" />

**Key Findings:**
Use simple language:
Use the simplest language possible for instructions and messages presented.

* _Avoid ambiguity:_ Avoid ambiguous terminology to prevent confusion.
* _Complement with visuals:_ Complement content with pictorial information when necessary.
* _Glossary in SL:_ Use a glossary in Sign Language if jargon is required.

## 6. Easy navigation
Navigation can often be confusing or unintuitive for Deaf users. To improve usability and accessibility, it is essential to design navigation paths that are clear, consistent, and meaningful.
* 🧭 One effective method is card sorting, which helps identify how Deaf users naturally group and interpret content, allowing for more intuitive navigation structures.

Figure 6 presents a basic example of a simplified navigation layout.

<img width="1023" height="558" alt="Guideline6" src="https://github.com/user-attachments/assets/4870282f-c47a-430c-b309-6b63cea6e06f" />

User-centered design:
Design interfaces that are accessible and user-friendly by involving users in the design and testing process.

Clear structure:
Maintain a clear structure to ensure intuitive navigation.

Simple navigation:
Provide navigation mechanisms or methods that are easy for users to operate.

Contextual layout orientation:
Define a vertical or horizontal orientation based on contextual factors, such as the placement of video pop-ups.

## 7. Tutorials and help

<img width="660" height="557" alt="Guideline7" src="https://github.com/user-attachments/assets/8f19eea3-8c13-4136-9453-ac7af0a99cf7" />


Help tutorials:
Include help tutorials that explain how to use specific segments or activities within the application.

Easy access to help:
Ensure the help section is easily accessible through buttons that trigger instructional messages or tooltips.

SL video support:
Provide complementary explanations via videos in Sign Language (SL).

Cross-guideline implementation:
Implement this guideline in conjunction with the SL, Videos, Text, and Plain Language guidelines.

## 8. Aesthetic and minimalist design

<img width="1129" height="1192" alt="Guideline8" src="https://github.com/user-attachments/assets/6d99b54a-3e1b-4d69-8af6-77dafb7143cc" />


Essential components only:
Include only the components that are strictly necessary for the functionality of the application.

Prioritize content and features:
Prioritize both content and functionalities to ensure that essential information and interactive elements are clearly visible.

Optimize layout and loading:
Carefully manage the loading sequence and spatial ordering of elements on the screen to optimize usability and user experience.

## 9. Familiar components

Real-world associations:
Include clear elements that have a direct association with real-world objects.

Familiar components:
Incorporate components familiar to the user and commonly found in mobile applications.

Thoughtful UI elements:
Carefully consider the use of interface elements—such as buttons, images, icons, labels, text fields, menus, and similar components—to enhance usability and user comfort.

## 10. Appropriate color schemes

Consistent color palette:
Assign a cohesive color palette to ensure visual consistency throughout the application.

Sufficient contrast:
Maintain adequate contrast between background colors and text to ensure readability and accessibility.

Appropriate and appealing colors:
Utilize striking colors that are both appropriate and visually appealing to the target audience.


## 11. Feedback messages

Clear outcomes:
Clearly express the outcomes of actions performed within the application.

Immediate feedback:
Explicitly display feedback messages immediately after any activity or user action.

Multisensory cues:
Employ visual cues and vibratory alerts as effective channels for conveying feedback.


## 12. Audio alerts

Clear auditory signals:
Employ clear and appropriate auditory signals as part of the feedback system.

Multimodal support:
Complement sounds with additional visual and sensory elements, such as color alerts, flashing patterns, or vibrations.

Non-verbal audio only:
Ensure that audio alerts serve exclusively as feedback mechanisms and do not include spoken language.

## 13. System visibility

<img width="876" height="599" alt="Guideline13" src="https://github.com/user-attachments/assets/412a0f67-4827-4851-9434-e8ff6c0e6756" />


Clear visual cues:
Use clear visual cues that effectively communicate what is happening within the application.

Sign Language integration:
Incorporate Sign Language elements where possible to enhance accessibility and user understanding.