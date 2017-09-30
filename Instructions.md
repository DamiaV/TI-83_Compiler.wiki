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
  <tr><td><i><code>χ</code></i></td><td><i><code>&amp;chi;</code></i></td><td><i>Coming v1.2</i></td></tr>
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

*WIP*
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
    <td></td>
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
</table>