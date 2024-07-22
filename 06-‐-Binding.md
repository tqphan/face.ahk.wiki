Each Binding is composed of two sub-sections named "Start" and "Stop". 

<p align="center"><img src="https://tqphan.github.io/img/ui-binding.jpeg" width="100%"></p>

Each sub-section has the following inputs: 
* Javascript Expression
* SendInput Expression
* Debounce

<h2 align="center">Javascript Expression</h2>
<h2 align="center">SendInput Expression</h2>
<h2 align="center">Debounce</h2>

Face.ahk processes each frame from the live camera feed. For every frame, the `Javascript Expression` is evaluated. When the `Javascript Expression` is evaluated to `true`, the content in the `SendInput Expression` is sent to AutoHotKey's SendInput function to be processed. For more information on AutoHotKey's SendInput function, please refer to [AutoHotKey documentation](https://www.autohotkey.com/docs/v2/lib/Send.htm#SendInputDetail). Use the Debounce slider to set the amount of time (in milliseconds) that `browInnerUp` must be evaluated to `true` before the SendInput Expression is executed.