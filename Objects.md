I haven't made many objects reskins, but I aspire to have more in the future

***

# Puffers
## Hydrogen bomb
Ever dreamed of your puffers lookin like hydrogen bombs?
Welp, you better be waking up to check this out!
To use it, please replace the **pufferfish** field in your ``Sprites.xml`` with:

<details>
<summary>Xml to copy!</summary>
<pre>
&lt;pufferFish path="wymiki/assetpack/objects/nitrogenbomb/" start="idle"&gt;
  &lt;Center/&gt;
  &lt;Loop id="idle" path="idle" delay="0.08"/&gt;
  &lt;Anim id="alert" path="alert" goto="alerted" delay="0.08"/&gt;
  &lt;Loop id="alerted" path="alerted" delay="0.08"/&gt;
  &lt;Anim id="explode" path="explode" goto="hidden" delay="0.08"/&gt;
  &lt;Anim id="unalert" path="alert" goto="idle" delay="0.08" frames="1,0"/&gt;
  &lt;Loop id="hidden" path="hidden" delay="0.08"/&gt;
  &lt;Anim id="recover" path="recover" goto="idle" delay="0.05"/&gt;
&lt;/pufferFish&gt;
</pre>
</details>

![2026-04-0201-32-58-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/2b38a337-f150-484f-904e-b433a4a2988d)
![2026-04-0201-33-12-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/3470a46d-31eb-4e00-a3e4-cf1f91871942)
![2026-04-0201-33-26-ezgif com-optimize](https://github.com/user-attachments/assets/04cee144-96b7-4096-a776-2cf244071f18)
