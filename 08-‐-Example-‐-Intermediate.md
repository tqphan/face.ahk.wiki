For this example, we will create a binding that presses the `w` key down on mouth pucker and releases the `w` key on un-pucker. We will use the blendshape named `mouthPucker` to accomplish this task. 

Open the Blendshapes window and inspect the value of `mouthPucker`. Here is a screen recording of the Blendshapes when I pucker my mouth. Noticed that the value of `mouthPucker` goes from 0 to 80.

<table width="100%">
    <tr>
      <th width="1000px">_neutral</th>
      <th width="1000px">mouthPucker</th>
    </tr>
  <tr colspan="2">
    <td align="center" colspan="2"><img src="https://tqphan.github.io/img/ui-example-Intermediate-bs.gif"></td>
  </tr>
  <tr>
    <td align="center"><img src="https://tqphan.github.io/img/bs/blendshape00000.jpg"></td>
    <td align="center"><img src="https://tqphan.github.io/img/bs/blendshape00038.jpg"></td>
  </tr>
</table>

In the "Start" sub-section of the Binding, enter the following information in the text fields:

* Javascript Expression: `mouthPucker > 50`
* SendInput Expression: `{w down}`
* Debounce: 0

In the "Stop" sub-section of the Binding, enter the following information in the text fields:

* Javascript Expression: `mouthPucker < 50`
* SendInput Expression: `{w up}`
* Debounce: 0

The Binding UI should look like this.

<img src="https://tqphan.github.io/img/ui-example-Intermediate.jpeg">

<p>

When `mouthPucker` is above 50, the `w` key will be pressed. When `mouthPucker` is below 50, the `w` key will be released. Keep in mind that the values used in the `mouthPucker` comparisons are different for each user. Be sure to check with the Blendshapes values to determine a value that works best for you.

Face.ahk processes each frame from the live camera feed. For every frame, the `Javascript Expression` is evaluated. When the `Javascript Expression` is evaluated to `true`, the content in the `SendInput Expression` is sent to AutoHotKey's SendInput function to be processed. For more information on AutoHotKey's SendInput function, please refer to [AutoHotKey documentation](https://www.autohotkey.com/docs/v2/lib/Send.htm#SendInputDetail). Use the Debounce slider to set the amount of time (in milliseconds) that `browInnerUp` must be evaluated to `true` before the SendInput Expression is executed.