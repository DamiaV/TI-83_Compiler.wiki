The following table shows all available calculator instructions.

Contents:
- [Special characters](#special-characters)
- [Instructions](#instructions)

### Special characters

**character cannot be used directly, alternative must be used instead*
<table>
  <tr><th>Character</th><th>Alternative</th><th>Note</th></tr>
  <tr><td><code>ʟ</code></td><td><code>&amp;list;</code> or <code>&amp;liste;</code></td><td></td></tr>
  <tr><td><code>ᴇ</code></td><td><code>&amp;expon;</code> or <code>&amp;expos;</code></td><td></td></tr>
  <tr><td><code>α</code></td><td><code>&amp;alpha;</code></td><td></td></tr>
  <tr><td><code>β</code></td><td><code>&amp;beta;</code> or <code>&amp;bêta;</code></td><td></td></tr>
  <tr><td><code>Δ</code></td><td><code>&amp;Delta;</code></td><td></td></tr>
  <tr><td><code>δ</code></td><td><code>&amp;delta;</code></td><td></td></tr>
  <tr><td><code>ε</code></td><td><code>&amp;epsilon;</code></td><td></td></tr>
  <tr><td><code>θ</code></td><td><code>&amp;theta;</code> or <code>&amp;thêta;</code></td><td></td></tr>
  <tr><td><code>λ</code></td><td><code>&amp;lambda;</code></td><td></td></tr>
  <tr><td><code>μ</code></td><td><code>&amp;mu;</code> or <code>µ</code></td><td>The alternative µ is the ASCII micro symbol</td></tr>
  <tr><td><code>π</code></td><td><code>&amp;pi;</code></td><td></td></tr>
  <tr><td><code>ρ</code></td><td><code>&amp;rho;</code> or <code>&amp;rhô;</code></td><td></td></tr>
  <tr><td><code>Σ</code></td><td><code>&amp;Sigma;</code></td><td></td></tr>
  <tr><td><code>σ</code></td><td><code>&amp;sigma;</code></td><td></td></tr>
  <tr><td><code>τ</code></td><td><code>&amp;tau;</code></td><td></td></tr>
  <tr><td><code>ϕ</code></td><td><code>&amp;phi;</code></td><td></td></tr>
  <tr><td><code>χ</code></td><td><code>&amp;chi;</code></td><td></td></tr>
  <tr><td><code>Ω</code></td><td><code>&amp;Omega;</code> or <code>&amp;Oméga;</code></td><td></td></tr>
  <tr><td><code>Ϝ</code></td><td><code>&amp;digamma;</code> or <code>&amp;F;</code></td><td></td></tr>
  <tr><td><code><sup>r</sup></code>*</td><td><code>&amp;exponr;</code> or <code>&amp;exposr;</code></td><td></td></tr>
  <tr><td><code><sup>T</sup></code>*</td><td><code>&amp;transpose;</code> or <code>&amp;transposée;</code></td><td></td></tr>
  <tr><td><code>²</code></td><td><code>^(2)</code></td><td></td></tr>
  <tr><td><code>³</code></td><td><code>^(3)</code></td><td></td></tr>
  <tr><td><code>⁻¹</code></td><td><code>^(-1)</code> or <code>^(_-1)</code></td><td></td></tr>
  <tr><td><code>x&#772;</code>*</td><td><code>&amp;xmean;</code> or <code>&amp;xmoy;</code></td><td></td></tr>
  <tr><td><code>y&#772;</code>*</td><td><code>&amp;ymean;</code> or <code>&amp;ymoy;</code></td><td></td></tr>
  <tr><td><code>p&#770;</code>*</td><td><code>&amp;pcirc;</code></td><td></td></tr>
  <tr><td><code>p&#770;<sub>1</sub></code>*</td><td><code>&amp;pcirc1;</code></td><td></td></tr>
  <tr><td><code>p&#770;<sub>2</sub></code>*</td><td><code>&amp;pcirc2;</code></td><td></td></tr>
  <tr><td><code>x&#772;<sub>1</sub></code>*</td><td><code>&amp;xmean1;</code> or <code>&amp;xmoy1;</code></td><td></td></tr>
  <tr><td><code>x&#772;<sub>2</sub></code>*</td><td><code>&amp;xmean2;</code> or <code>&amp;xmoy2;</code></td><td></td></tr>
  <tr><td><code><b>N</b></code>*</td><td><code>&amp;N;</code></td><td></td></tr>
  <tr><td><code>&#9723;</code>*</td><td><code>&amp;square;</code> or <code>&amp;carré;</code></td><td>Square plot pointer</td></tr>
  <tr><td><code>+</code>*</td><td><code>&amp;cross;</code> or <code>&amp;croix;</code></td><td>Cross plot pointer</td></tr>
  <tr><td><code>·</code></td><td><code>&amp;dot;</code> or <code>&amp;point;</code></td><td>Pixel plot pointer</td></tr>
</table>

Instructions like `Zθmax` can be written with alternative characters (`Z&theta;max`).

Lists can be written as:
- `ʟLIST`
- `&list;LIST` or `&liste;LIST`
- `listLIST` or `listeLIST`

### Instructions

<table>
  <tr>
    <th colspan="2">Calculator</th>
    <th colspan="2">Source file (if different)</th>
    <th rowspan="2">Token</th>
    <th rowspan="2">Note</th>
  </tr>
  <tr>
    <th>English</th>
    <th>French</th>
    <th>English</th>
    <th>French</th>
  </tr>
  <tr>
    <td colspan="2"><code>&#9654;DMS</code></td>
    <td colspan="2"><code>&gt;DMS</code></td>
    <td><code>0x01</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9654;Dec</code></td>
    <td colspan="2"><code>&gt;Dec</code></td>
    <td><code>0x02</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9654;Frac</code></td>
    <td colspan="2"><code>&gt;Frac</code></td>
    <td><code>0x03</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>→</code></td>
    <td colspan="2"><code>-&gt;</code></td>
    <td><code>0x04</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>BoxPlot</code></td>
    <td><code>Carré</code></td>
    <td colspan="2"></td>
    <td><code>0x05</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>[</code></td>
    <td colspan="2"></td>
    <td><code>0x06</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>]</code></td>
    <td colspan="2"></td>
    <td><code>0x07</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>{</code></td>
    <td colspan="2"></td>
    <td><code>0x08</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>}</code></td>
    <td colspan="2"></td>
    <td><code>0x09</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><sup>r</sup></code></td>
    <td><code>&amp;exponr;</code></td>
    <td><code>&amp;exposr;</code></td>
    <td><code>0x0A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>°</code></td>
    <td colspan="2"></td>
    <td><code>0x0B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>⁻¹</code></td>
    <td colspan="2"><code>⁻¹</code> or <code>^(-1)</code> or <code>^(_-1)</code></td>
    <td><code>0x0C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>²</code></td>
    <td colspan="2"><code>²</code> or <code>^(2)</code></td>
    <td><code>0x0D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><sup>T</sup></code></td>
    <td><code>&amp;transpose;</code></td>
    <td><code>&amp;transposée;</code></td>
    <td><code>0x0E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>³</code></td>
    <td colspan="2"><code>³</code> or <code>^(3)</code></td>
    <td><code>0x0F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>(</code></td>
    <td colspan="2"></td>
    <td><code>0x10</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>)</code></td>
    <td colspan="2"></td>
    <td><code>0x11</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>round(</code></td>
    <td><code>arrondi(</code></td>
    <td colspan="2"></td>
    <td><code>0x12</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>pxl-Test(</code></td>
    <td colspan="2"></td>
    <td><code>0x13</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>augment(</code></td>
    <td><code>chaîne(</code></td>
    <td colspan="2"></td>
    <td><code>0x14</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>rowSwap(</code></td>
    <td><code>permutLigne(</code></td>
    <td colspan="2"></td>
    <td><code>0x15</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>row+(</code></td>
    <td><code>ligne+(</code></td>
    <td colspan="2"></td>
    <td><code>0x16</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>*row(</code></td>
    <td><code>*ligne(</code></td>
    <td colspan="2"></td>
    <td><code>0x17</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>*row+(</code></td>
    <td><code>*ligne+(</code></td>
    <td colspan="2"></td>
    <td><code>0x18</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>max(</code></td>
    <td colspan="2"></td>
    <td><code>0x19</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>min(</code></td>
    <td colspan="2"></td>
    <td><code>0x1A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>R&#9654;Pr(</code></td>
    <td colspan="2"><code>R&gt;Pr(</code></td>
    <td><code>0x1B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>R&#9654;Pθ(</code></td>
    <td colspan="2"><code>R&gt;Pθ(</code></td>
    <td><code>0xC</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>P&#9654;Rx(</code></td>
    <td colspan="2"><code>P&gt;Rx(</code></td>
    <td><code>0x1D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>P&#9654;Ry(</code></td>
    <td colspan="2"><code>P&gt;Ry(</code></td>
    <td><code>0x1E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>median(</code></td>
    <td><code>médiane(</code></td>
    <td colspan="2"></td>
    <td><code>0x1F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>randM(</code></td>
    <td><code>matAléat(</code></td>
    <td colspan="2"></td>
    <td><code>0x20</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>mean(</code></td>
    <td><code>moyenne(</code></td>
    <td colspan="2"></td>
    <td><code>0x21</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>solve(</code></td>
    <td><code>résoudre(</code></td>
    <td colspan="2"></td>
    <td><code>0x22</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>seq(</code></td>
    <td><code>suite(</code></td>
    <td colspan="2"></td>
    <td><code>0x23</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>fnInt(</code></td>
    <td><code>intégrFonct(</code></td>
    <td colspan="2"></td>
    <td><code>0x24</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>nDeriv(</code></td>
    <td><code>nbreDériv(</code></td>
    <td colspan="2"></td>
    <td><code>0x25</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>fMin(</code></td>
    <td><code>xfMin(</code></td>
    <td colspan="2"></td>
    <td><code>0x27</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>fMax(</code></td>
    <td><code>xfMax(</code></td>
    <td colspan="2"></td>
    <td><code>0x28</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code> </code></td>
    <td colspan="2"></td>
    <td><code>0x29</code></td>
    <td>Space character</td>
  </tr>
  <tr>
    <td colspan="2"><code>"</code></td>
    <td colspan="2"></td>
    <td><code>0x2A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>,</code></td>
    <td colspan="2"></td>
    <td><code>0x2B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><i>i</i></code></td>
    <td colspan="2"><code>i_</code></td>
    <td><code>0x2C</code></td>
    <td>Imaginary number</td>
  </tr>
  <tr>
    <td colspan="2"><code>!</code></td>
    <td colspan="2"></td>
    <td><code>0x2D</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>CubicReg</code></td>
    <td><code>RégCubique</code></td>
    <td colspan="2"></td>
    <td><code>0x2E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>QuartReg</code></td>
    <td><code>RegQuatre</code></td>
    <td colspan="2"></td>
    <td><code>0x2F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>0</code> to <code>9</code></td>
    <td colspan="2"></td>
    <td><code>0x30</code> to <code>0x39</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>.</code></td>
    <td colspan="2"></td>
    <td><code>0x3A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ᴇ</code></td>
    <td><code>ᴇ</code> or <code>&amp;expon;</code></td>
    <td><code>ᴇ</code> or <code>&amp;expos;</code></td>
    <td><code>0x3B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>or</code></td>
    <td><code>ou</code></td>
    <td colspan="2"></td>
    <td><code>0x3C</code></td>
    <td>Don't forget spaces before and after</td>
  </tr>
  <tr>
    <td><code>xor</code></td>
    <td><code>ouExcl</code></td>
    <td colspan="2"></td>
    <td><code>0x3D</code></td>
    <td>Don't forget spaces before and after</td>
  </tr>
  <tr>
    <td colspan="2"><code>:</code></td>
    <td colspan="2"></td>
    <td><code>0x3E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>and</code></td>
    <td><code>et</code></td>
    <td colspan="2"></td>
    <td><code>0x40</code></td>
    <td>Don't forget spaces before and after</td>
  </tr>
  <tr>
    <td colspan="2"><code>A</code> to <code>Z</code></td>
    <td colspan="2"></td>
    <td><code>0x41</code> to <code>0x5A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>θ</code></td>
    <td><code>θ</code> or <code>&amp;theta;</code></td>
    <td><code>θ</code> or <code>&amp;thêta;</code></td>
    <td><code>0x5B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>[A]</code> to <code>[J]</code></td>
    <td colspan="2"></td>
    <td><code>0x5C00</code> to <code>0x5C09</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>L<sub>1</sub></code> to <code>L<sub>6</sub></code></td>
    <td colspan="2"><code>L1</code> to <code>L6</code></td>
    <td><code>0x5D00</code> to <code>0x5D06</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>1</sub></code> to <code>Y<sub>9</sub></code></td>
    <td colspan="2"><code>Y1</code> to <code>Y9</code></td>
    <td><code>0x5E10</code> to <code>0x5E18</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>0</sub></code></td>
    <td colspan="2"><code>Y0</code></td>
    <td><code>0x5E19</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>X<sub>1T</sub></code></td>
    <td colspan="2"><code>X1T</code></td>
    <td><code>0x5E20</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>1T</sub></code></td>
    <td colspan="2"><code>Y1T</code></td>
    <td><code>0x5E21</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>X<sub>2T</sub></code></td>
    <td colspan="2"><code>X2T</code></td>
    <td><code>0x5E22</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>2T</sub></code></td>
    <td colspan="2"><code>Y2T</code></td>
    <td><code>0x5E23</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>X<sub>3T</sub></code></td>
    <td colspan="2"><code>X3T</code></td>
    <td><code>0x5E24</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>3T</sub></code></td>
    <td colspan="2"><code>Y3T</code></td>
    <td><code>0x5E25</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>X<sub>4T</sub></code></td>
    <td colspan="2"><code>X4T</code></td>
    <td><code>0x5E26</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>4T</sub></code></td>
    <td colspan="2"><code>Y4T</code></td>
    <td><code>0x5E27</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>X<sub>5T</sub></code></td>
    <td colspan="2"><code>X5T</code></td>
    <td><code>0x5E28</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>5T</sub></code></td>
    <td colspan="2"><code>Y5T</code></td>
    <td><code>0x5E29</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>X<sub>6T</sub></code></td>
    <td colspan="2"><code>X6T</code></td>
    <td><code>0x5E2A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Y<sub>6T</sub></code></td>
    <td colspan="2"><code>Y6T</code></td>
    <td><code>0x5E2B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>r<sub>1</sub></code> to <code>r<sub>6</sub></code></td>
    <td colspan="2"><code>r1</code> to <code>r6</code></td>
    <td><code>0x5E40</code> to <code>0x5E45</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>u</code></td>
    <td colspan="2"><code>_u</code></td>
    <td><code>0x5E80</code></td>
    <td>Sequence variable</td>
  </tr>
  <tr>
    <td colspan="2"><code>v</code></td>
    <td colspan="2"><code>_v</code></td>
    <td><code>0x5E81</code></td>
    <td>Sequence variable</td>
  </tr>
  <tr>
    <td colspan="2"><code>w</code></td>
    <td colspan="2"><code>_w</code></td>
    <td><code>0x5E82</code></td>
    <td>Sequence variable</td>
  </tr>
  <tr>
    <td colspan="2"><code>prgm</code></td>
    <td colspan="2"></td>
    <td><code>0x5F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Pic1</code> to <code>Pic9</code></td>
    <td><code>Img1</code> to <code>Img9</code></td>
    <td colspan="2"></td>
    <td><code>0x6000</code> to <code>0x6008</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Pic0</code></td>
    <td><code>Img0</code></td>
    <td colspan="2"></td>
    <td><code>0x6009</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>GDB1</code> to <code>GDB9</code></td>
    <td><code>BDG1</code> to <code>BDG9</code></td>
    <td colspan="2"></td>
    <td><code>0x6100</code> to <code>0x6108</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>GDB0</code></td>
    <td><code>BDG0</code></td>
    <td colspan="2"></td>
    <td><code>0x6109</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>RegEq</code></td>
    <td><code>EqReg</code></td>
    <td colspan="2"></td>
    <td><code>0x6201</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>n</code></td>
    <td colspan="2"><code>_n</code></td>
    <td><code>0x6202</code></td>
    <td>Variable n</td>
  </tr>
  <tr>
    <td colspan="2"><code>x&#772;</code></td>
    <td><code>&amp;xmean;</code></td>
    <td><code>&amp;xmoy;</code></td>
    <td><code>0x6203</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Σx</code></td>
    <td colspan="2"></td>
    <td><code>0x6204</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Σx²</code></td>
    <td colspan="2"></td>
    <td><code>0x6205</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Sx</code></td>
    <td colspan="2"></td>
    <td><code>0x6206</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>σx</code></td>
    <td colspan="2"></td>
    <td><code>0x6207</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>minX</code></td>
    <td colspan="2"></td>
    <td><code>0x6208</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>maxX</code></td>
    <td colspan="2"></td>
    <td><code>0x6209</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>minY</code></td>
    <td colspan="2"></td>
    <td><code>0x620A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>maxY</code></td>
    <td colspan="2"></td>
    <td><code>0x620B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>y&#772;</code></td>
    <td><code>&amp;ymean;</code></td>
    <td><code>&amp;ymoy;</code></td>
    <td><code>0x620C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Σy</code></td>
    <td colspan="2"></td>
    <td><code>0x620D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Σy²</code></td>
    <td colspan="2"></td>
    <td><code>0x620E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Sy</code></td>
    <td colspan="2"></td>
    <td><code>0x620F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>σy</code></td>
    <td colspan="2"></td>
    <td><code>0x6210</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Σxy</code></td>
    <td colspan="2"></td>
    <td><code>0x6211</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>r</code></td>
    <td colspan="2"><code>_r</code></td>
    <td><code>0x6212</code></td>
    <td>Variable r</td>
  </tr>
  <tr>
    <td colspan="2"><code>Med</code></td>
    <td colspan="2"></td>
    <td><code>0x6213</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Q<sub>1</sub></code></td>
    <td colspan="2"><code>Q1</code></td>
    <td><code>0x6214</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Q<sub>3</sub></code></td>
    <td colspan="2"><code>Q3</code></td>
    <td><code>0x6215</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>a</code></td>
    <td colspan="2"><code>_a</code></td>
    <td><code>0x6216</code></td>
    <td>Variable a</td>
  </tr>
  <tr>
    <td colspan="2"><code>b</code></td>
    <td colspan="2"><code>_b</code></td>
    <td><code>0x6217</code></td>
    <td>Variable b</td>
  </tr>
  <tr>
    <td colspan="2"><code>c</code></td>
    <td colspan="2"><code>_c</code></td>
    <td><code>0x6218</code></td>
    <td>Variable c</td>
  </tr>
  <tr>
    <td colspan="2"><code>d</code></td>
    <td colspan="2"><code>_d</code></td>
    <td><code>0x6219</code></td>
    <td>Variable d</td>
  </tr>
  <tr>
    <td colspan="2"><code>e</code></td>
    <td colspan="2"><code>_e</code></td>
    <td><code>0x621A</code></td>
    <td>Variable e</td>
  </tr>
  <tr>
    <td colspan="2"><code>x<sub>1</sub></code></td>
    <td colspan="2"><code>x1</code></td>
    <td><code>0x621B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>x<sub>2</sub></code></td>
    <td colspan="2"><code>x2</code></td>
    <td><code>0x621C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>x<sub>3</sub></code></td>
    <td colspan="2"><code>x3</code></td>
    <td><code>0x621D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>y<sub>1</sub></code></td>
    <td colspan="2"><code>y1</code></td>
    <td><code>0x621E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>y<sub>2</sub></code></td>
    <td colspan="2"><code>y2</code></td>
    <td><code>0x621F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>y<sub>3</sub></code></td>
    <td colspan="2"><code>y3</code></td>
    <td><code>0x6220</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><i>n</i></code></td>
    <td colspan="2"><code>n_</code></td>
    <td><code>0x6221</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>p</code></td>
    <td colspan="2"><code>_p</code></td>
    <td><code>0x6222</code></td>
    <td>Variable p</td>
  </tr>
  <tr>
    <td colspan="2"><code>z</code></td>
    <td colspan="2"><code>_z</code></td>
    <td><code>0x6223</code></td>
    <td>Variable z</td>
  </tr>
  <tr>
    <td colspan="2"><code>t</code></td>
    <td colspan="2"><code>_t</code></td>
    <td><code>0x6224</code></td>
    <td>Variable t</td>
  </tr>
  <tr>
    <td colspan="2"><code>χ²</code></td>
    <td colspan="2"></td>
    <td><code>0x6225</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ϝ</code></td>
    <td colspan="2"><code>&amp;digamma;</code> or <code>&amp;F;</code></td>
    <td><code>0x6226</code></td>
    <td>Digamma</td>
  </tr>
  <tr>
    <td colspan="2"><code>df</code></td>
    <td colspan="2"></td>
    <td><code>0x6227</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>p&#770;</code></td>
    <td colspan="2"><code>&amp;pcirc;</code></td>
    <td><code>0x6228</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>p&#770;<sub>1</sub></code></td>
    <td colspan="2"><code>&amp;pcirc1;</code></td>
    <td><code>0x6229</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>p&#770;<sub>2</sub></code></td>
    <td colspan="2"><code>&amp;pcirc2;</code></td>
    <td><code>0x622A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>x&#772;<sub>1</sub></code></td>
    <td><code>&amp;xmean1;</code></td>
    <td><code>&amp;xmoy1;</code></td>
    <td><code>0x622B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Sx<sub>1</sub></code></td>
    <td colspan="2"><code>Sx1</code></td>
    <td><code>0x622C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>n<sub>1</sub></code></td>
    <td colspan="2"><code>n1</code></td>
    <td><code>0x622D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>x&#772;<sub>2</sub></code></td>
    <td><code>&amp;xmean2;</code></td>
    <td><code>&amp;xmoy2;</code></td>
    <td><code>0x622E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Sx<sub>2</sub></code></td>
    <td colspan="2"><code>Sx2</code></td>
    <td><code>0x622F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>n<sub>2</sub></code></td>
    <td colspan="2"><code>n2</code></td>
    <td><code>0x6230</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Sxp</code></td>
    <td colspan="2"></td>
    <td><code>0x6231</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>lower</code></td>
    <td><code>inf</code></td>
    <td colspan="2"></td>
    <td><code>0x6232</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>upper</code></td>
    <td><code>sup</code></td>
    <td colspan="2"></td>
    <td><code>0x6233</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>s</code></td>
    <td colspan="2"><code>_s</code></td>
    <td><code>0x6234</code></td>
    <td>Variable s</td>
  </tr>
  <tr>
    <td colspan="2"><code>r²</code></td>
    <td colspan="2"></td>
    <td><code>0x6235</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>R²</code></td>
    <td colspan="2"></td>
    <td><code>0x6236</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZXscl</code></td>
    <td><code>ZXpas</code></td>
    <td colspan="2"></td>
    <td><code>0x6300</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZYscl</code></td>
    <td><code>ZYpas</code></td>
    <td colspan="2"></td>
    <td><code>0x6301</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Xscl</code></td>
    <td><code>Xgrad</code></td>
    <td colspan="2"></td>
    <td><code>0x6302</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Yscl</code></td>
    <td><code>Ygrad</code></td>
    <td colspan="2"></td>
    <td><code>0x6303</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>u(<i>n</i>Min)</code></td>
    <td colspan="2"><code>u(nMin)</code></td>
    <td><code>0x6304</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>v(<i>n</i>Min)</code></td>
    <td colspan="2"><code>v(nMin)</code></td>
    <td><code>0x6305</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Zu(<i>n</i>Min)</code></td>
    <td colspan="2"><code>Zu(nMin)</code></td>
    <td><code>0x6308</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Zv(<i>n</i>Min)</code></td>
    <td colspan="2"><code>Zv(nMin)</code></td>
    <td><code>0x6309</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Xmin</code></td>
    <td colspan="2"></td>
    <td><code>0x630A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Xmax</code></td>
    <td colspan="2"></td>
    <td><code>0x630B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ymin</code></td>
    <td colspan="2"></td>
    <td><code>0x630C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ymax</code></td>
    <td colspan="2"></td>
    <td><code>0x630D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Tmin</code></td>
    <td colspan="2"></td>
    <td><code>0x630E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Tmax</code></td>
    <td colspan="2"></td>
    <td><code>0x630F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>θmin</code></td>
    <td colspan="2"></td>
    <td><code>0x6310</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>θmax</code></td>
    <td colspan="2"></td>
    <td><code>0x6311</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZXmin</code></td>
    <td colspan="2"></td>
    <td><code>0x6312</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZXmax</code></td>
    <td colspan="2"></td>
    <td><code>0x6313</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZYmin</code></td>
    <td colspan="2"></td>
    <td><code>0x6314</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZYmax</code></td>
    <td colspan="2"></td>
    <td><code>0x6315</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Zθmin</code></td>
    <td colspan="2"></td>
    <td><code>0x6316</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Zθmax</code></td>
    <td colspan="2"></td>
    <td><code>0x6317</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZTmin</code></td>
    <td colspan="2"></td>
    <td><code>0x6318</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZTmax</code></td>
    <td colspan="2"></td>
    <td><code>0x6319</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>TblStart</code></td>
    <td><code>DébutTbl</code></td>
    <td colspan="2"></td>
    <td><code>0x631A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PlotStart</code></td>
    <td><code>PointDébut</code></td>
    <td colspan="2"></td>
    <td><code>0x631B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZPlotStart</code></td>
    <td><code>ZPointDébut</code></td>
    <td colspan="2"></td>
    <td><code>0x631C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><i>n</i>Max</code></td>
    <td colspan="2"><code>nMax</code></td>
    <td><code>0x631D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Z<i>n</i>Max</code></td>
    <td colspan="2"><code>ZnMax</code></td>
    <td><code>0x631E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><i>n</i>Min</code></td>
    <td colspan="2"><code>nMin</code></td>
    <td><code>0x631F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Z<i>n</i>Min</code></td>
    <td colspan="2"><code>ZnMin</code></td>
    <td><code>0x6320</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ΔTbl</code></td>
    <td><code>PasTbl</code></td>
    <td colspan="2"></td>
    <td><code>0x6321</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Tstep</code></td>
    <td><code>Tpas</code></td>
    <td colspan="2"></td>
    <td><code>0x6322</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>θstep</code></td>
    <td><code>θpas</code></td>
    <td colspan="2"></td>
    <td><code>0x6323</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZTstep</code></td>
    <td><code>ZTpas</code></td>
    <td colspan="2"></td>
    <td><code>0x6324</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Zθstep</code></td>
    <td><code>Zθpas</code></td>
    <td colspan="2"></td>
    <td><code>0x6325</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ΔX</code></td>
    <td><code>PasX</code></td>
    <td colspan="2"></td>
    <td><code>0x6326</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ΔY</code></td>
    <td><code>PasY</code></td>
    <td colspan="2"></td>
    <td><code>0x6327</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>XFact</code></td>
    <td colspan="2"></td>
    <td><code>0x6328</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>YFact</code></td>
    <td colspan="2"></td>
    <td><code>0x6329</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>TblInput</code></td>
    <td><code>EntréeTbl</code></td>
    <td colspan="2"></td>
    <td><code>0x632A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><b>N</b></code></td>
    <td colspan="2"><code>&amp;N;</code></td>
    <td><code>0x632B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>I%</code></td>
    <td colspan="2"></td>
    <td><code>0x632C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PV</code></td>
    <td><code>ValAct</code></td>
    <td colspan="2"></td>
    <td><code>0x632D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>PMT</code></td>
    <td colspan="2"></td>
    <td><code>0x632E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>FV</code></td>
    <td><code>ValAcq</code></td>
    <td colspan="2"></td>
    <td><code>0x632F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>P/Y</code></td>
    <td><code>Ech/An</code></td>
    <td colspan="2"></td>
    <td><code>0x6330</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>C/Y</code></td>
    <td><code>Pér/An</code></td>
    <td colspan="2"></td>
    <td><code>0x6331</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>w(<i>n</i>Min)</code></td>
    <td colspan="2"><code>w(nMin)</code></td>
    <td><code>0x6332</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Zw(<i>n</i>Min)</code></td>
    <td colspan="2"><code>Zw(nMin)</code></td>
    <td><code>0x6333</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PlotStep</code></td>
    <td><code>GraphPas</code></td>
    <td colspan="2"></td>
    <td><code>0x6334</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZPlotStep</code></td>
    <td><code>ZGraphPas</code></td>
    <td colspan="2"></td>
    <td><code>0x6335</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Xres</code></td>
    <td colspan="2"></td>
    <td><code>0x6336</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZXres</code></td>
    <td colspan="2"></td>
    <td><code>0x6337</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Radian</code></td>
    <td colspan="2"></td>
    <td><code>0x64</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Degree</code></td>
    <td><code>Degré</code></td>
    <td colspan="2"></td>
    <td><code>0x65</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Normal</code></td>
    <td colspan="2"></td>
    <td><code>0x66</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Sci</code></td>
    <td colspan="2"></td>
    <td><code>0x67</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Eng</code></td>
    <td><code>Ing</code></td>
    <td colspan="2"></td>
    <td><code>0x68</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Float</code></td>
    <td><code>Flottant</code></td>
    <td colspan="2"></td>
    <td><code>0x69</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>=</code></td>
    <td colspan="2"></td>
    <td><code>0x6A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&lt;</code></td>
    <td colspan="2"></td>
    <td><code>0x6B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&gt;</code></td>
    <td colspan="2"></td>
    <td><code>0x6C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>≤</code></td>
    <td colspan="2"><code>&lt;=</code></td>
    <td><code>0x6D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>≥</code></td>
    <td colspan="2"><code>&gt;=</code></td>
    <td><code>0x6E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>≠</code></td>
    <td colspan="2"><code>!=</code></td>
    <td><code>0x6F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>+</code></td>
    <td colspan="2"></td>
    <td><code>0x70</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>-</code></td>
    <td colspan="2"></td>
    <td><code>0x71</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Ans</code></td>
    <td><code>Rép</code></td>
    <td colspan="2"></td>
    <td><code>0x72</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Fix</code></td>
    <td><code>Fixe</code></td>
    <td colspan="2"></td>
    <td><code>0x73</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Horiz</code></td>
    <td colspan="2"></td>
    <td><code>0x74</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Full</code></td>
    <td><code>PleinEcr</code></td>
    <td colspan="2"></td>
    <td><code>0x75</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Func</code></td>
    <td><code>Fonct</code></td>
    <td colspan="2"></td>
    <td><code>0x76</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Param</code></td>
    <td colspan="2"></td>
    <td><code>0x77</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Polar</code></td>
    <td><code>Polaire</code></td>
    <td colspan="2"></td>
    <td><code>0x78</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Seq</code></td>
    <td><code>Suite</code></td>
    <td colspan="2"></td>
    <td><code>0x79</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>IndpntAuto</code></td>
    <td><code>ValeursAuto</code></td>
    <td colspan="2"></td>
    <td><code>0x7A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>IndpntAsk</code></td>
    <td><code>ValeursDem</code></td>
    <td colspan="2"></td>
    <td><code>0x7B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DependAuto</code></td>
    <td><code>CalculsAuto</code></td>
    <td colspan="2"></td>
    <td><code>0x7C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DependAsk</code></td>
    <td><code>CalculsDem</code></td>
    <td colspan="2"></td>
    <td><code>0x7D</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Sequential</code></td>
    <td><code>Séquentiel</code></td>
    <td colspan="2"></td>
    <td><code>0x7E00</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Simul</code></td>
    <td colspan="2"></td>
    <td><code>0x7E01</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PolarGC</code></td>
    <td><code>CoordPol</code></td>
    <td colspan="2"></td>
    <td><code>0x7E02</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>RectGC</code></td>
    <td><code>CoordRect</code></td>
    <td colspan="2"></td>
    <td><code>0x7E03</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>CoordOn</code></td>
    <td><code>CoordAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E04</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>CoordOff</code></td>
    <td><code>CoordNAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E05</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Connected</code></td>
    <td><code>Relié</code></td>
    <td colspan="2"></td>
    <td><code>0x7E06</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Dot</code></td>
    <td><code>NonRelié</code></td>
    <td colspan="2"></td>
    <td><code>0x7E07</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>AxesOn</code></td>
    <td><code>AxesAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E08</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>AxesOff</code></td>
    <td><code>AxesNAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E09</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>GridOn</code></td>
    <td><code>QuadAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E0A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>GridOff</code></td>
    <td><code>QuadNAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E0B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>LabelOn</code></td>
    <td><code>EtiqAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E0C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>LabelOff</code></td>
    <td><code>EtiqNAff</code></td>
    <td colspan="2"></td>
    <td><code>0x7E0D</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Web</code></td>
    <td><code>Toile</code></td>
    <td colspan="2"></td>
    <td><code>0x7E0E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Time</code></td>
    <td><code>f(n)</code></td>
    <td colspan="2"></td>
    <td><code>0x7E0F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>uvAxes</code></td>
    <td colspan="2"></td>
    <td><code>0x7E10</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>vwAxes</code></td>
    <td colspan="2"></td>
    <td><code>0x7E11</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>uwAxes</code></td>
    <td colspan="2"></td>
    <td><code>0x7E12</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9723;</code></td>
    <td><code>&amp;square;</code></td>
    <td><code>&amp;carré;</code></td>
    <td><code>0x7F</code></td>
    <td>Square plot pointer</td>
  </tr>
  <tr>
    <td colspan="2"><code>+</code></td>
    <td><code>&amp;cross;</code></td>
    <td><code>&amp;croix;</code></td>
    <td><code>0x80</code></td>
    <td>Cross plot pointer</td>
  </tr>
  <tr>
    <td colspan="2"><code>·</code></td>
    <td><code>·</code> or <code>&amp;dot;</code></td>
    <td><code>·</code> or <code>&amp;point;</code></td>
    <td><code>0x81</code></td>
    <td>Pixel plot pointer</td>
  </tr>
  <tr>
    <td colspan="2"><code>*</code></td>
    <td colspan="2"></td>
    <td><code>0x82</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>/</code></td>
    <td colspan="2"></td>
    <td><code>0x83</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Trace</code></td>
    <td colspan="2"></td>
    <td><code>0x84</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ClrDraw</code></td>
    <td><code>EffDessin</code></td>
    <td colspan="2"></td>
    <td><code>0x85</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZStandard</code></td>
    <td colspan="2"></td>
    <td><code>0x86</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZTrig</code></td>
    <td colspan="2"></td>
    <td><code>0x87</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZBox</code></td>
    <td><code>Zboîte</code></td>
    <td colspan="2"></td>
    <td><code>0x88</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Zoom In</code></td>
    <td><code>Zoom +</code></td>
    <td colspan="2"></td>
    <td><code>0x89</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Zoom Out</code></td>
    <td><code>Zoom -</code></td>
    <td colspan="2"></td>
    <td><code>0x8A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZSquare</code></td>
    <td><code>ZOrthonormal</code></td>
    <td colspan="2"></td>
    <td><code>0x8B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZInteger</code></td>
    <td><code>ZEntier</code></td>
    <td colspan="2"></td>
    <td><code>0x8C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZPrevious</code></td>
    <td><code>ZPrécédent</code></td>
    <td colspan="2"></td>
    <td><code>0x8D</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZDecimal</code></td>
    <td><code>ZDécimal</code></td>
    <td colspan="2"></td>
    <td><code>0x8E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ZoomStat</code></td>
    <td colspan="2"></td>
    <td><code>0x8F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZoomRcl</code></td>
    <td><code>ZoomRpl</code></td>
    <td colspan="2"></td>
    <td><code>0x90</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PrintScreen</code></td>
    <td><code>ImprEcr</code></td>
    <td colspan="2"></td>
    <td><code>0x91</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZoomSto</code></td>
    <td><code>SauveFen</code></td>
    <td colspan="2"></td>
    <td><code>0x92</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Text(</code></td>
    <td><code>Texte(</code></td>
    <td colspan="2"></td>
    <td><code>0x93</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>nPr</code></td>
    <td><code>Arrangement</code></td>
    <td colspan="2"></td>
    <td><code>0x94</code></td>
    <td>Don't forget spaces before and after</td>
  </tr>
  <tr>
    <td><code>nCr</code></td>
    <td><code>Combinaison</code></td>
    <td colspan="2"></td>
    <td><code>0x95</code></td>
    <td>Don't forget spaces before and after</td>
  </tr>
  <tr>
    <td><code>FnOn</code></td>
    <td><code>FonctAff</code></td>
    <td colspan="2"></td>
    <td><code>0x96</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>FnOff</code></td>
    <td><code>FonctNAff</code></td>
    <td colspan="2"></td>
    <td><code>0x97</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>StorePic</code></td>
    <td><code>SauveImage</code></td>
    <td colspan="2"></td>
    <td><code>0x98</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>RecallPic</code></td>
    <td><code>RappelImage</code></td>
    <td colspan="2"></td>
    <td><code>0x99</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>StoreGBD</code></td>
    <td><code>SauveBDG</code></td>
    <td colspan="2"></td>
    <td><code>0x9A</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>RecallGBD</code></td>
    <td><code>RappelBDG</code></td>
    <td colspan="2"></td>
    <td><code>0x9B</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Line(</code></td>
    <td><code>Ligne(</code></td>
    <td colspan="2"></td>
    <td><code>0x9C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Vertical</code></td>
    <td><code>Verticale</code></td>
    <td colspan="2"></td>
    <td><code>0x9D</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Pt-On(</code></td>
    <td><code>Pt-Aff(</code></td>
    <td colspan="2"></td>
    <td><code>0x9E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Pt-Off(</code></td>
    <td><code>Pt-NAff(</code></td>
    <td colspan="2"></td>
    <td><code>0x9F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Pt-Change(</code></td>
    <td colspan="2"></td>
    <td><code>0xA0</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Pxl-On(</code></td>
    <td><code>Pxl-Aff(</code></td>
    <td colspan="2"></td>
    <td><code>0xA1</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Pxl-Off(</code></td>
    <td><code>Pxl-NAff(</code></td>
    <td colspan="2"></td>
    <td><code>0xA2</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Pxl-Change(</code></td>
    <td colspan="2"></td>
    <td><code>0xA3</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Shade(</code></td>
    <td><code>Ombre(</code></td>
    <td colspan="2"></td>
    <td><code>0xA4</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Circle(</code></td>
    <td><code>Cercle(</code></td>
    <td colspan="2"></td>
    <td><code>0xA5</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Horizontal</code></td>
    <td><code>Horizontale</code></td>
    <td colspan="2"></td>
    <td><code>0xA6</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Tangent(</code></td>
    <td><code>Tangente(</code></td>
    <td colspan="2"></td>
    <td><code>0xA7</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DrawInv</code></td>
    <td><code>DessinRecip</code></td>
    <td colspan="2"></td>
    <td><code>0xA8</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>DrawF</code></td>
    <td><code>DessFonct</code></td>
    <td colspan="2"></td>
    <td><code>0xA9</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Str1</code> to <code>Str9</code></td>
    <td><code>Chaîne1</code> to <code>Chaîne9</code></td>
    <td colspan="2"></td>
    <td><code>0xAA00</code> to <code>0xAA08</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Str0</code></td>
    <td><code>Chaîne0</code></td>
    <td colspan="2"></td>
    <td><code>0xAA09</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>rand</code></td>
    <td><code>NbrAléat</code></td>
    <td colspan="2"></td>
    <td><code>0xAB</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>π</code></td>
    <td colspan="2"><code>π</code> or <code>&amp;pi;</code></td>
    <td><code>0xAC</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>getKey</code></td>
    <td><code>codeTouch(</code></td>
    <td colspan="2"></td>
    <td><code>0xAD</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>'</code></td>
    <td colspan="2"></td>
    <td><code>0xAE</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>?</code></td>
    <td colspan="2"></td>
    <td><code>0xAF</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>-</code></td>
    <td colspan="2"><code>_-</code></td>
    <td><code>0xB0</code></td>
    <td>Negative sign</td>
  </tr>
  <tr>
    <td><code>int(</code></td>
    <td><code>partEnt(</code></td>
    <td colspan="2"></td>
    <td><code>0xB1</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>abs(</code></td>
    <td colspan="2"></td>
    <td><code>0xB2</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>det(</code></td>
    <td><code>dét(</code></td>
    <td colspan="2"></td>
    <td><code>0xB3</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>identity(</code></td>
    <td><code>identité(</code></td>
    <td colspan="2"></td>
    <td><code>0xB4</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>dim(</code></td>
    <td colspan="2"></td>
    <td><code>0xB5</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>sum(</code></td>
    <td><code>somme(</code></td>
    <td colspan="2"></td>
    <td><code>0xB6</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>prod(</code></td>
    <td colspan="2"></td>
    <td><code>0xB7</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>not(</code></td>
    <td><code>non(</code></td>
    <td colspan="2"></td>
    <td><code>0xB8</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>iPart(</code></td>
    <td><code>ent(</code></td>
    <td colspan="2"></td>
    <td><code>0xB9</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>fPart(</code></td>
    <td><code>partDéc(</code></td>
    <td colspan="2"></td>
    <td><code>0xBA</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>npv(</code></td>
    <td><code>vActNet(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB00</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>irr(</code></td>
    <td><code>tauxRi(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB01</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>bal(</code></td>
    <td><code>paSolde(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB02</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ΣPrn(</code></td>
    <td><code>paSomPrinc(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB03</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ΣInt(</code></td>
    <td><code>paInt(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB04</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9654;Nom(</code></td>
    <td colspan="2"><code>>Nom(</code></code></td>
    <td><code>0xBB05</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9654;Eff(</code></td>
    <td colspan="2"><code>>Eff(</code></code></td>
    <td><code>0xBB06</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>dbd(</code></td>
    <td><code>jed(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB07</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>lcm(</code></td>
    <td><code>ppcm(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB08</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>gcd(</code></td>
    <td><code>pgcd(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB09</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>randInt(</code></td>
    <td><code>entAléat(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB0A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>randBin(</code></td>
    <td><code>BinAléat(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB0B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>sub(</code></td>
    <td><code>sous-Chaîne(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB0C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>stdDev(</code></td>
    <td><code>ecart-type(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB0D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>variance(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB0E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>inString(</code></td>
    <td><code>carChaîne(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB0F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>normalcdf(</code></td>
    <td><code>normalFRép(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB10</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>invNorm(</code></td>
    <td><code>FracNormale(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB11</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tcdf(</code></td>
    <td><code>studentFRép(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB12</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>χ²cdf(</code></td>
    <td><code>χ²FRép(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB13</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Ϝcdf(</code></td>
    <td><code>ϜFRép(</code></td>
    <td><code>Fcdf(</code></td>
    <td><code>FFRép(</code></td>
    <td><code>0xBB14</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>binompdf(</code></td>
    <td><code>binomFdp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB15</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>binomcdf(</code></td>
    <td><code>binomFRép(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB16</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>poissonpdf(</code></td>
    <td><code>poissonFdp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB17</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>poissoncdf(</code></td>
    <td><code>poissonFRép(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB18</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>geometpdf(</code></td>
    <td><code>géometFdp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB19</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>geometcdf(</code></td>
    <td><code>géometFRép(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB1A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>normalpdf(</code></td>
    <td><code>normalFdp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB1B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tpdf(</code></td>
    <td><code>studentFdp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB1C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>χ²pdf(</code></td>
    <td><code>χ²Fdp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB1D</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Ϝpdf(</code></td>
    <td><code>ϜFdp(</code></td>
    <td><code>Fpdf(</code></td>
    <td><code>FFdp(</code></td>
    <td><code>0xBB1E</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>randNorm(</code></td>
    <td><code>normAléat(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB1F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tvm_Pmt(</code></td>
    <td><code>vat_Pmt(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB20</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tvm_I%</code></td>
    <td><code>vat_I%</code></td>
    <td colspan="2"></td>
    <td><code>0xBB21</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tvm_PV</code></td>
    <td><code>vat_Vact</code></td>
    <td colspan="2"></td>
    <td><code>0xBB22</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tvm_<b>N</b></code></td>
    <td><code>vat_<b>N</b></code></td>
    <td><code>tvm_N</code></td>
    <td><code>vat_N</code></td>
    <td><code>0xBB23</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tvm_FV</code></td>
    <td><code>vat_Vacq</code></td>
    <td colspan="2"></td>
    <td><code>0xBB24</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>conj(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB25</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>real(</code></td>
    <td><code>réel(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB26</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>imag(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB27</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>angle(</code></td>
    <td><code>argument(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB28</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>cumSum(</code></td>
    <td><code>somCum(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB29</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>expr(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB2A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>length(</code></td>
    <td><code>longueur(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB2B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ΔList(</code></td>
    <td><code>ΔListe(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB2C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ref(</code></td>
    <td><code>Gauss(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB2D</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>rref(</code></td>
    <td><code>Gauss-Jordan(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB2E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9654;Rect</code></td>
    <td colspan="2"><code>&gt;Rect</code></td>
    <td><code>0xBB2F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>&#9654;Polar</code></td>
    <td><code>&#9654;Polaire</code></td>
    <td><code>&gt;Polar</code></td>
    <td><code>&gt;Polaire</code></td>
    <td><code>0xBB30</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code><i>e</i></code></td>
    <td><code>e_</code></td>
    <td colspan="2"></td>
    <td><code>0xBB31</code></td>
    <td>Exponential number (Euler's constant)</td>
  </tr>
  <tr>
    <td><code>SinReg</code></td>
    <td><code>RegSin</code></td>
    <td colspan="2"></td>
    <td><code>0xBB32</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Logistic</code></td>
    <td><code>Logistique</code></td>
    <td colspan="2"></td>
    <td><code>0xBB33</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>LinRegTTest</code></td>
    <td><code>RegLinTTest</code></td>
    <td colspan="2"></td>
    <td><code>0xBB34</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>ShadeNorm(</code></td>
    <td><code>OmbreNorm(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB35</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Shade_t(</code></td>
    <td><code>Ombre_t(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB36</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Shadeχ²(</code></td>
    <td><code>Ombreχ²(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB37</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ShadeϜ(</code></td>
    <td><code>OmbreϜ(</code></td>
    <td><code>ShadeF(</code></td>
    <td><code>OmbreF(</code></td>
    <td><code>0xBB38</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Matr&#9654;list(</code></td>
    <td><code>Matr&#9654;liste(</code></td>
    <td><code>Matr>list(</code></code></td>
    <td><code>Matr>liste(</code></code></td>
    <td><code>0xBB39</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>List&#9654;matr(</code></td>
    <td><code>Liste&#9654;matr(</code></td>
    <td><code>List>matr(</code></code></td>
    <td><code>Liste>matr(</code></code></td>
    <td><code>0xBB3A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Z-Test(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB3B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>T-Test</code></td>
    <td colspan="2"></td>
    <td><code>0xBB3C</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>2-SampZTest(</code></td>
    <td><code>2-CompZTest(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB3D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>1-PropZTest(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB3E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>2-PropZTest(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB3F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>χ²-Test(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB40</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZInterval</code></td>
    <td><code>ZIntConf</code></td>
    <td colspan="2"></td>
    <td><code>0xBB41</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>2-SampZInt(</code></td>
    <td><code>2-CompZInt(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB42</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>1-PropZInt(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB43</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>2-PropZInt(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB44</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>GraphStyle(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB45</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>2-SampTTest</code></td>
    <td><code>2-CompTTest</code></td>
    <td colspan="2"></td>
    <td><code>0xBB46</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>2-SampFTest</code></td>
    <td><code>2-CompFTest</code></td>
    <td colspan="2"></td>
    <td><code>0xBB47</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>TInterval</code></td>
    <td><code>TIntConf</code></td>
    <td colspan="2"></td>
    <td><code>0xBB48</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>2-SampTInt</code></td>
    <td><code>2-CompTInt</code></td>
    <td colspan="2"></td>
    <td><code>0xBB49</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>SetUpEditor</code></td>
    <td><code>ListesDéfaut</code></td>
    <td colspan="2"></td>
    <td><code>0xBB4A</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Pmt_End</code></td>
    <td><code>Pmt_Fin</code></td>
    <td colspan="2"></td>
    <td><code>0xBB4B</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Pmt_Bgn</code></td>
    <td><code>Pmt_Déb</code></td>
    <td colspan="2"></td>
    <td><code>0xBB4C</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Real</code></td>
    <td><code>Réel</code></td>
    <td colspan="2"></td>
    <td><code>0xBB4D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>re^θ<i>i</i></code></td>
    <td colspan="2"><code>re^θi</code></td>
    <td><code>0xBB4E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>a+b<i>i</i></code></td>
    <td colspan="2"><code>a+bi</code></td>
    <td><code>0xBB4F</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ExprOn</code></td>
    <td><code>ExprAff</code></td>
    <td colspan="2"></td>
    <td><code>0xBB50</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ExprOff</code></td>
    <td><code>ExprNAff</code></td>
    <td colspan="2"></td>
    <td><code>0xBB51</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ClrAllLists</code></td>
    <td><code>EffToutListes</code></td>
    <td colspan="2"></td>
    <td><code>0xBB52</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>GetCalc(</code></td>
    <td><code>CaptVar(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB53</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DelVar</code></td>
    <td><code>EffVar</code></td>
    <td colspan="2"></td>
    <td><code>0xBB54</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>Equ&#9654;String(</code></td>
    <td><code>Equ&#9654;Chaîne(</code></td>
    <td><code>Equ&gt;String(</code></td>
    <td><code>Equ&gt;Chaîne(</code></td>
    <td><code>0xBB55</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>String&#9654;Equ(</code></td>
    <td><code>Chaîne&#9654;Equ(</code></td>
    <td><code>String&gt;Equ(</code></td>
    <td><code>Chaîne&gt;Equ(</code></td>
    <td><code>0xBB56</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Clear Entries</code></td>
    <td><code>Efface Entrées</code></td>
    <td colspan="2"></td>
    <td><code>0xBB57</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Select(</code></td>
    <td><code>Sélect(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB58</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ANOVA(</code></td>
    <td><code>ANUVA(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB59</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ModBoxPlot(</code></td>
    <td><code>GraphBoitMoust</code></td>
    <td colspan="2"></td>
    <td><code>0xBB5A</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>NormProbPlot</code></td>
    <td><code>GraphProbNorm</code></td>
    <td colspan="2"></td>
    <td><code>0xBB5B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>G-T</code></td>
    <td colspan="2"></td>
    <td><code>0xBB64</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ZoomFit</code></td>
    <td><code>ZMinMax</code></td>
    <td colspan="2"></td>
    <td><code>0xBB65</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DiagnostiOn</code></td>
    <td><code>CorrelAff</code></td>
    <td colspan="2"></td>
    <td><code>0xBB66</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DiagnosticOff</code></td>
    <td><code>CorrelNAff</code></td>
    <td colspan="2"></td>
    <td><code>0xBB67</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Archive</code></td>
    <td colspan="2"></td>
    <td><code>0xBB68</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>UnArchive</code></td>
    <td><code>Désarchive</code></td>
    <td colspan="2"></td>
    <td><code>0xBB69</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Asm(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB6A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>AsmComp(</code></td>
    <td colspan="2"></td>
    <td><code>0xBB6B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>AsmPrgm</code></td>
    <td colspan="2"></td>
    <td><code>0xBB6C</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Á</code></td>
    <td colspan="2"></td>
    <td><code>0xBB6E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>À</code></td>
    <td colspan="2"></td>
    <td><code>0xBB6F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Â</code></td>
    <td colspan="2"></td>
    <td><code>0xBB70</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ä</code></td>
    <td colspan="2"></td>
    <td><code>0xBB71</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>á</code></td>
    <td colspan="2"></td>
    <td><code>0xBB72</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>à</code></td>
    <td colspan="2"></td>
    <td><code>0xBB73</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>â</code></td>
    <td colspan="2"></td>
    <td><code>0xBB74</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ä</code></td>
    <td colspan="2"></td>
    <td><code>0xBB75</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>É</code></td>
    <td colspan="2"></td>
    <td><code>0xBB76</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>È</code></td>
    <td colspan="2"></td>
    <td><code>0xBB77</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ê</code></td>
    <td colspan="2"></td>
    <td><code>0xBB78</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ë</code></td>
    <td colspan="2"></td>
    <td><code>0xBB79</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>é</code></td>
    <td colspan="2"></td>
    <td><code>0xBB7A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>è</code></td>
    <td colspan="2"></td>
    <td><code>0xBB7B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ê</code></td>
    <td colspan="2"></td>
    <td><code>0xBB7C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ë</code></td>
    <td colspan="2"></td>
    <td><code>0xBB7D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ì</code></td>
    <td colspan="2"></td>
    <td><code>0xBB7F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Î</code></td>
    <td colspan="2"></td>
    <td><code>0xBB80</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ï</code></td>
    <td colspan="2"></td>
    <td><code>0xBB81</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>í</code></td>
    <td colspan="2"></td>
    <td><code>0xBB82</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ì</code></td>
    <td colspan="2"></td>
    <td><code>0xBB83</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>î</code></td>
    <td colspan="2"></td>
    <td><code>0xBB84</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ï</code></td>
    <td colspan="2"></td>
    <td><code>0xBB85</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ó</code></td>
    <td colspan="2"></td>
    <td><code>0xBB86</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ò</code></td>
    <td colspan="2"></td>
    <td><code>0xBB87</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ô</code></td>
    <td colspan="2"></td>
    <td><code>0xBB88</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ö</code></td>
    <td colspan="2"></td>
    <td><code>0xBB89</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ó</code></td>
    <td colspan="2"></td>
    <td><code>0xBB8A</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ò</code></td>
    <td colspan="2"></td>
    <td><code>0xBB8B</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ô</code></td>
    <td colspan="2"></td>
    <td><code>0xBB8C</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ö</code></td>
    <td colspan="2"></td>
    <td><code>0xBB8D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ú</code></td>
    <td colspan="2"></td>
    <td><code>0xBB8E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ù</code></td>
    <td colspan="2"></td>
    <td><code>0xBB8F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Û</code></td>
    <td colspan="2"></td>
    <td><code>0xBB90</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ü</code></td>
    <td colspan="2"></td>
    <td><code>0xBB91</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ú</code></td>
    <td colspan="2"></td>
    <td><code>0xBB92</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ù</code></td>
    <td colspan="2"></td>
    <td><code>0xBB93</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>û</code></td>
    <td colspan="2"></td>
    <td><code>0xBB94</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ü</code></td>
    <td colspan="2"></td>
    <td><code>0xBB95</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ç</code></td>
    <td colspan="2"></td>
    <td><code>0xBB96</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ç</code></td>
    <td colspan="2"></td>
    <td><code>0xBB97</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ñ</code></td>
    <td colspan="2"></td>
    <td><code>0xBB98</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ñ</code></td>
    <td colspan="2"></td>
    <td><code>0xBB99</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>¿</code></td>
    <td colspan="2"></td>
    <td><code>0xBB9D</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>¡</code></td>
    <td colspan="2"></td>
    <td><code>0xBB9E</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>α</code></td>
    <td colspan="2"><code>&amp;alpha;</code></td>
    <td><code>0xBB9F</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>β</code></td>
    <td><code>&amp;beta;</code></td>
    <td><code>&amp;bêta;</code></td>
    <td><code>0xBBA0</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Δ</code></td>
    <td colspan="2"><code>&amp;Delta;</code></td>
    <td><code>0xBBA2</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>δ</code></td>
    <td colspan="2"><code>&amp;delta;</code></td>
    <td><code>0xBBA3</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ε</code></td>
    <td colspan="2"><code>&amp;epsilon;</code></td>
    <td><code>0xBBA4</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>λ</code></td>
    <td colspan="2"><code>&amp;lambda;</code></td>
    <td><code>0xBBA5</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>μ</code></td>
    <td colspan="2"><code>μ</code> or <code>µ</code> or <code>&amp;mu;</code></td>
    <td><code>0xBBA6</code></td>
    <td>The first letter is the greek letter mu while the second one is the micro sign</td>
  </tr>
  <tr>
    <td colspan="2"><code>ρ</code></td>
    <td><code>&amp;rho;</code></td>
    <td><code>&amp;rhô;</code></td>
    <td><code>0xBBA8</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Σ</code></td>
    <td colspan="2"><code>&amp;Sigma;</code></td>
    <td><code>0xBBA9</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>φ</code></td>
    <td colspan="2"><code>&amp;phi;</code></td>
    <td><code>0xBBAB</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Ω</code></td>
    <td><code>&amp;Omega;</code></td>
    <td><code>&amp;Oméga;</code></td>
    <td><code>0xBBAC</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>a</code> to <code>k</code></td>
    <td colspan="2"></td>
    <td><code>0xBBB0</code> to <code>0xBBBB</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>l</code> to <code>z</code></td>
    <td colspan="2"></td>
    <td><code>0xBBBC</code> to <code>0xBBCA</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>σ</code></td>
    <td colspan="2"><code>&amp;sigma;</code></td>
    <td><code>0xBBCB</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>τ</code></td>
    <td colspan="2"><code>&amp;tau;</code></td>
    <td><code>0xBBCC</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Í</code></td>
    <td colspan="2"></td>
    <td><code>0xBBCD</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>√(</code></td>
    <td><code>√(</code> or <code>sqrt(</code></td>
    <td><code>√(</code> or <code>racine(</code></td>
    <td><code>0xBC</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#8731;(</code></td>
    <td><code>&#8731;(</code> or <code>cbrt(</code></td>
    <td><code>&#8731;(</code> or <code>racine3(</code></td>
    <td><code>0xBD</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ln(</code></td>
    <td colspan="2"></td>
    <td><code>0xBE</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><i>e</i>^(</code></td>
    <td colspan="2"><code>e^(</code></td>
    <td><code>0xBF</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>log(</code></td>
    <td colspan="2"></td>
    <td><code>0xC0</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>&#9192;^(</code></td>
    <td colspan="2"><code>10^(</code></td>
    <td><code>0xC1</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>sin(</code></td>
    <td colspan="2"></td>
    <td><code>0xC2</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Arcsin(</code></td>
    <td colspan="2"></td>
    <td><code>0xC3</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>cos(</code></td>
    <td colspan="2"></td>
    <td><code>0xC4</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Arccos(</code></td>
    <td colspan="2"></td>
    <td><code>0xC5</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>tan(</code></td>
    <td colspan="2"></td>
    <td><code>0xC6</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Arctan(</code></td>
    <td colspan="2"></td>
    <td><code>0xC7</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>sinh(</code></td>
    <td><code>sh(</code></td>
    <td colspan="2"></td>
    <td><code>0xC8</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Arcsinh(</code></td>
    <td><code>Argsh(</code></td>
    <td colspan="2"></td>
    <td><code>0xC9</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>cosh(</code></td>
    <td><code>ch(</code></td>
    <td colspan="2"></td>
    <td><code>0xCA</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Arccosh(</code></td>
    <td><code>Argch(</code></td>
    <td colspan="2"></td>
    <td><code>0xCB</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>tanh(</code></td>
    <td><code>th(</code></td>
    <td colspan="2"></td>
    <td><code>0xCC</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Arctanh(</code></td>
    <td><code>Argth(</code></td>
    <td colspan="2"></td>
    <td><code>0xCD</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>If</code></td>
    <td colspan="2"></td>
    <td><code>0xCE</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Then</code></td>
    <td colspan="2"></td>
    <td><code>0xCF</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Else</code></td>
    <td colspan="2"></td>
    <td><code>0xD0</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>While</code></td>
    <td colspan="2"></td>
    <td><code>0xD1</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Repeat</code></td>
    <td colspan="2"></td>
    <td><code>0xD2</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>For(</code></td>
    <td colspan="2"></td>
    <td><code>0xD3</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>End</code></td>
    <td colspan="2"></td>
    <td><code>0xD4</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Return</code></td>
    <td colspan="2"></td>
    <td><code>0xD5</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Lbl</code></td>
    <td colspan="2"></td>
    <td><code>0xD6</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Goto</code></td>
    <td colspan="2"></td>
    <td><code>0xD7</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Pause</code></td>
    <td colspan="2"></td>
    <td><code>0xD8</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Stop</code></td>
    <td colspan="2"></td>
    <td><code>0xD9</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>IS&gt;(</code></td>
    <td colspan="2"></td>
    <td><code>0xDA</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>DS&lt;(</code></td>
    <td colspan="2"></td>
    <td><code>0xDB</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Input</code></td>
    <td colspan="2"></td>
    <td><code>0xDC</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Prompt</code></td>
    <td colspan="2"></td>
    <td><code>0xDD</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Disp</code></td>
    <td colspan="2"></td>
    <td><code>0xDE</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>DispGraph</code></td>
    <td><code>AffGraph</code></td>
    <td colspan="2"></td>
    <td><code>0xDF</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Output(</code></td>
    <td colspan="2"></td>
    <td><code>0xE0</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ClrHome</code></td>
    <td><code>EffEcr</code></td>
    <td colspan="2"></td>
    <td><code>0xE1</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Fill(</code></td>
    <td><code>Remplir(</code></td>
    <td colspan="2"></td>
    <td><code>0xE2</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>SortA(</code></td>
    <td><code>Tricroi(</code></td>
    <td colspan="2"></td>
    <td><code>0xE3</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>SortD(</code></td>
    <td><code>TriDécroi(</code></td>
    <td colspan="2"></td>
    <td><code>0xE4</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>DispTable</code></td>
    <td><code>AffTable</code></td>
    <td colspan="2"></td>
    <td><code>0xE5</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>Menu(</code></td>
    <td colspan="2"></td>
    <td><code>0xE6</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Send(</code></td>
    <td><code>Envoi(</code></td>
    <td colspan="2"></td>
    <td><code>0xE7</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Get(</code></td>
    <td><code>Capt(</code></td>
    <td colspan="2"></td>
    <td><code>0xE8</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PlotsOn</code></td>
    <td><code>GraphAff</code></td>
    <td colspan="2"></td>
    <td><code>0xE9</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>PlotsOff</code></td>
    <td><code>GraphNAff</code></td>
    <td colspan="2"></td>
    <td><code>0xEA</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>ʟ</code></td>
    <td><code>&amp;list;</code></td>
    <td><code>&amp;liste;</code></td>
    <td><code>0xEB</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Plot1(</code></td>
    <td><code>Graph1(</code></td>
    <td colspan="2"></td>
    <td><code>0xEC</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Plot2(</code></td>
    <td><code>Graph2(</code></td>
    <td colspan="2"></td>
    <td><code>0xED</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Plot3(</code></td>
    <td><code>Graph3(</code></td>
    <td colspan="2"></td>
    <td><code>0xEE</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code>^</code></td>
    <td colspan="2"></td>
    <td><code>0xF0</code></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2"><code><sup>x</sup>√</code></td>
    <td><code>&amp;xrt;</code></td>
    <td><code>&amp;racinex;</code></td>
    <td><code>0xF1</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>1-Var Stats</code></td>
    <td><code>Stats 1-Var</code></td>
    <td colspan="2"></td>
    <td><code>0xF2</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>2-Var Stats</code></td>
    <td><code>Stats 2-Var</code></td>
    <td colspan="2"></td>
    <td><code>0xF3</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>LinReg(a+bx)</code></td>
    <td><code>RegLin(a+bx)</code></td>
    <td colspan="2"></td>
    <td><code>0xF4</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>ExpReg</code></td>
    <td><code>RegExp</code></td>
    <td colspan="2"></td>
    <td><code>0xF5</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>LnReg</code></td>
    <td><code>RegLn</code></td>
    <td colspan="2"></td>
    <td><code>0xF6</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>PwrReg</code></td>
    <td><code>RegPuiss</code></td>
    <td colspan="2"></td>
    <td><code>0xF7</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td colspan="2"><code>Med-Med</code></td>
    <td colspan="2"></td>
    <td><code>0xF8</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>QuadReg</code></td>
    <td><code>RegQuad</code></td>
    <td colspan="2"></td>
    <td><code>0xF9</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>ClrList</code></td>
    <td><code>EffListe</code></td>
    <td colspan="2"></td>
    <td><code>0xFA</code></td>
    <td>Don't forget the space at the end</td>
  </tr>
  <tr>
    <td><code>ClrTable</code></td>
    <td><code>EffTable</code></td>
    <td colspan="2"></td>
    <td><code>0xFB</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Histogram</code></td>
    <td><code>Histogramme</code></td>
    <td colspan="2"></td>
    <td><code>0xFC</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>xyLine</code></td>
    <td><code>Polygone</code></td>
    <td colspan="2"></td>
    <td><code>0xFD</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>Scatter</code></td>
    <td><code>Nuage</code></td>
    <td colspan="2"></td>
    <td><code>0xFE</code></td>
    <td></td>
  </tr>
  <tr>
    <td><code>LinReg(ax+b)</code></td>
    <td><code>RegLin(ax+b)</code></td>
    <td colspan="2"></td>
    <td><code>0xFF</code></td>
    <td></td>
  </tr>
</table>