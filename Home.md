
<xml xmlns="http://www.w3.org/1999/xhtml" collection="true">
  <block type="tick_analysis" id="@_YiC?:1@MYz`7kKLsuL" collapsed="true">
    <statement name="TICKANALYSIS_STACK">
      <block type="variables_set" id="_|ysK~}Z4a[71,p9zC55">
        <field name="VAR">fnc:NewCandle</field>
        <value name="VALUE">
          <block type="logic_boolean" id="n*fK2mjnqALV#IlG!.a6">
            <field name="BOOL">FALSE</field>
          </block>
        </value>
        <next>
          <block type="controls_if" id="=qHbdAiIjE[d?jh.CvW3">
            <mutation elseif="1"></mutation>
            <value name="IF0">
              <block type="logic_negate" id="HBx1=1kOd)svw6s}m0z]">
                <value name="BOOL">
                  <block type="variables_get" id="8~Bxsf9z{q]Y#19Gi]Zq">
                    <field name="VAR">fnc:OpenTime</field>
                  </block>
                </value>
              </block>
            </value>
            <statement name="DO0">
              <block type="variables_set" id="1^Cph2=]v{CNP%0YWU8M">
                <field name="VAR">fnc:OpenTime</field>
                <value name="VALUE">
                  <block type="read_ohlc" id="h!9P#lmI2~{grTE%[2ti">
                    <field name="OHLCFIELD_LIST">epoch</field>
                    <field name="CANDLEINTERVAL_LIST">default</field>
                    <value name="CANDLEINDEX">
                      <shadow type="math_number" id="aS+qt4]Nd%:bjO{V9Q*V">
                        <field name="NUM">1</field>
                      </shadow>
                    </value>
                  </block>
                </value>
              </block>
            </statement>
            <value name="IF1">
              <block type="logic_compare" id="`snhup2K7-P_:NvRfqB}">
                <field name="OP">NEQ</field>
                <value name="A">
                  <block type="variables_get" id="R.ze$f330JT0gwStk|AM">
                    <field name="VAR">fnc:OpenTime</field>
                  </block>
                </value>
                <value name="B">
                  <block type="read_ohlc" id="3,=AkXFMIN@O30UAbCZC">
                    <field name="OHLCFIELD_LIST">epoch</field>
                    <field name="CANDLEINTERVAL_LIST">default</field>
                    <value name="CANDLEINDEX">
                      <shadow type="math_number" id="oA4F6V$cQeCplySVC#{f">
                        <field name="NUM">1</field>
                      </shadow>
                    </value>
                  </block>
                </value>
              </block>
            </value>
            <statement name="DO1">
              <block type="variables_set" id="dY,!r2`3TRP:ECaB|^GT">
                <field name="VAR">fnc:OpenTime</field>
                <value name="VALUE">
                  <block type="read_ohlc" id="x)@N1WR:zhAeMAQIcnzz">
                    <field name="OHLCFIELD_LIST">epoch</field>
                    <field name="CANDLEINTERVAL_LIST">default</field>
                    <value name="CANDLEINDEX">
                      <shadow type="math_number" id="6mW=K7QVc~OrMYF2iy`q">
                        <field name="NUM">1</field>
                      </shadow>
                    </value>
                  </block>
                </value>
                <next>
                  <block type="variables_set" id="HKFVcuon_rp5UeDk?@(%">
                    <field name="VAR">fnc:NewCandle</field>
                    <value name="VALUE">
                      <block type="logic_boolean" id="+hZcd(lKH^u:Za4XBGKx">
                        <field name="BOOL">TRUE</field>
                      </block>
                    </value>
                  </block>
                </next>
              </block>
            </statement>
          </block>
        </next>
      </block>
    </statement>
  </block>
  <block type="procedures_defreturn" id="-|@@]uK{nsklMoxf=h#5" collapsed="true">
    <field name="NAME">new candle</field>
    <comment pinned="false" h="80" w="160">New Candle block by Fruitfella</comment>
    <value name="RETURN">
      <block type="variables_get" id="JKymQG^nhT0[;JM%u?7D">
        <field name="VAR">fnc:NewCandle</field>
      </block>
    </value>
  </block>
</xml>