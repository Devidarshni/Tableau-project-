# Tableau-project-
Creating a simple Dashboard to explore the Tableau 
<?xml version='1.0' encoding='utf-8' ?>

<!-- build 20253.25.1117.1115                               -->
<workbook original-version='18.1' source-build='2025.3.0 (20253.25.1117.1115)' source-platform='win' version='18.1' xmlns:user='http://www.tableausoftware.com/xml/user'>
  <document-format-change-manifest>
    <AccessibleZoneTabOrder />
    <AnimationOnByDefault />
    <CascadingFilters />
    <DashboardGridOverlay />
    <MapboxVectorStylesAndLayers />
    <MarkAnimation />
    <ObjectModelEncapsulateLegacy />
    <ObjectModelExtractV2 />
    <ObjectModelTableType />
    <SchemaViewerObjectModel />
    <SetMembershipControl />
    <SheetIdentifierTracking />
    <_.fcp.VConnDownstreamExtractsWithWarnings.true...VConnDownstreamExtractsWithWarnings />
    <WindowsPersistSimpleIdentifiers />
    <ZoneBackgroundTransparency />
  </document-format-change-manifest>
  <preferences>
    <preference name='ui.encoding.shelf.height' value='24' />
    <preference name='ui.shelf.height' value='26' />
  </preferences>
  <datasources>
    <datasource caption='Union (Dataset)' inline='true' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' version='18.1'>
      <connection class='federated'>
        <named-connections>
          <named-connection caption='Dataset' name='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4'>
            <connection class='excel-direct' cleaning='no' compat='no' dataRefreshTime='' filename='C:/Users/Hp/Desktop/Dataset.xlsx' interpretationMode='0' password='' server='' validate='no' />
          </named-connection>
        </named-connections>
        <relation all='true' name='Union' type='union'>
          <columns header='yes'>
            <column datatype='integer' name='QUANTITYORDERED' />
            <column datatype='real' name='PRICEEACH' />
            <column datatype='real' name='SALES' />
            <column datatype='date' date-parse-format='yyyy' name='Year' />
            <column datatype='string' name='Product' />
            <column datatype='string' name='CUSTOMERNAME' />
            <column datatype='string' name='CITY' />
            <column datatype='string' name='COUNTRY' />
            <column datatype='string' name='FullName' />
            <column datatype='real' name='Tax' />
            <column datatype='real' name='Profit' />
            <column datatype='string' name='Sheet' />
            <column datatype='string' name='Table Name' />
          </columns>
          <relation connection='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4' name='Sheet1' table='[Sheet1$]' type='table'>
            <columns gridOrigin='A1:K235:no:A1:K235:0' header='yes' outcome='6'>
              <column datatype='integer' name='QUANTITYORDERED' ordinal='0' />
              <column datatype='real' name='PRICEEACH' ordinal='1' />
              <column datatype='real' name='SALES' ordinal='2' />
              <column datatype='integer' name='Year' ordinal='3' />
              <column datatype='string' name='Product' ordinal='4' />
              <column datatype='string' name='CUSTOMERNAME' ordinal='5' />
              <column datatype='string' name='CITY' ordinal='6' />
              <column datatype='string' name='COUNTRY' ordinal='7' />
              <column datatype='string' name='FullName' ordinal='8' />
              <column datatype='real' name='Tax' ordinal='9' />
              <column datatype='real' name='Profit' ordinal='10' />
            </columns>
          </relation>
          <relation connection='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4' name='Sheet2' table='[Sheet2$]' type='table'>
            <columns gridOrigin='A1:K1346:no:A1:K1346:0' header='yes' outcome='6'>
              <column datatype='integer' name='QUANTITYORDERED' ordinal='0' />
              <column datatype='real' name='PRICEEACH' ordinal='1' />
              <column datatype='real' name='SALES' ordinal='2' />
              <column datatype='integer' name='Year' ordinal='3' />
              <column datatype='string' name='Product' ordinal='4' />
              <column datatype='string' name='CUSTOMERNAME' ordinal='5' />
              <column datatype='string' name='CITY' ordinal='6' />
              <column datatype='string' name='COUNTRY' ordinal='7' />
              <column datatype='string' name='FullName' ordinal='8' />
              <column datatype='real' name='Tax' ordinal='9' />
              <column datatype='real' name='Profit' ordinal='10' />
            </columns>
          </relation>
          <relation connection='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4' name='Sheet3' table='[Sheet3$]' type='table'>
            <columns gridOrigin='A1:K1001:no:A1:K1001:0' header='yes' outcome='6'>
              <column datatype='integer' name='QUANTITYORDERED' ordinal='0' />
              <column datatype='real' name='PRICEEACH' ordinal='1' />
              <column datatype='real' name='SALES' ordinal='2' />
              <column datatype='integer' name='Year' ordinal='3' />
              <column datatype='string' name='Product' ordinal='4' />
              <column datatype='string' name='CUSTOMERNAME' ordinal='5' />
              <column datatype='string' name='CITY' ordinal='6' />
              <column datatype='string' name='COUNTRY' ordinal='7' />
              <column datatype='string' name='FullName' ordinal='8' />
              <column datatype='real' name='Tax' ordinal='9' />
              <column datatype='real' name='Profit' ordinal='10' />
            </columns>
          </relation>
        </relation>
        <metadata-records>
          <metadata-record class='capability'>
            <remote-name />
            <remote-type>0</remote-type>
            <parent-name>[Union]</parent-name>
            <remote-alias />
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>QUANTITYORDERED</remote-name>
            <remote-type>20</remote-type>
            <local-name>[QUANTITYORDERED]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>QUANTITYORDERED</remote-alias>
            <ordinal>0</ordinal>
            <local-type>integer</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>PRICEEACH</remote-name>
            <remote-type>5</remote-type>
            <local-name>[PRICEEACH]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>PRICEEACH</remote-alias>
            <ordinal>1</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>SALES</remote-name>
            <remote-type>5</remote-type>
            <local-name>[SALES]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>SALES</remote-alias>
            <ordinal>2</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>Year</remote-name>
            <remote-type>20</remote-type>
            <local-name>[Year]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>Year</remote-alias>
            <ordinal>3</ordinal>
            <local-type>integer</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>Product</remote-name>
            <remote-type>130</remote-type>
            <local-name>[Product]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>Product</remote-alias>
            <ordinal>4</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>CUSTOMERNAME</remote-name>
            <remote-type>130</remote-type>
            <local-name>[CUSTOMERNAME]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>CUSTOMERNAME</remote-alias>
            <ordinal>5</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>CITY</remote-name>
            <remote-type>130</remote-type>
            <local-name>[CITY]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>CITY</remote-alias>
            <ordinal>6</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>COUNTRY</remote-name>
            <remote-type>130</remote-type>
            <local-name>[COUNTRY]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>COUNTRY</remote-alias>
            <ordinal>7</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>FullName</remote-name>
            <remote-type>130</remote-type>
            <local-name>[FullName]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>FullName</remote-alias>
            <ordinal>8</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>Tax</remote-name>
            <remote-type>5</remote-type>
            <local-name>[Tax]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>Tax</remote-alias>
            <ordinal>9</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>Profit</remote-name>
            <remote-type>5</remote-type>
            <local-name>[Profit]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>Profit</remote-alias>
            <ordinal>10</ordinal>
            <local-type>real</local-type>
            <aggregation>Sum</aggregation>
            <contains-null>true</contains-null>
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>Sheet</remote-name>
            <remote-type>129</remote-type>
            <local-name>[Sheet]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>Sheet</remote-alias>
            <ordinal>11</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
          <metadata-record class='column'>
            <remote-name>Table Name</remote-name>
            <remote-type>129</remote-type>
            <local-name>[Table Name]</local-name>
            <parent-name>[Union]</parent-name>
            <remote-alias>Table Name</remote-alias>
            <ordinal>12</ordinal>
            <local-type>string</local-type>
            <aggregation>Count</aggregation>
            <contains-null>true</contains-null>
            <collation flag='1' name='LEN_RIN_S2' />
            <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
          </metadata-record>
        </metadata-records>
      </connection>
      <aliases enabled='yes' />
      <column datatype='string' name='[CITY]' role='dimension' semantic-role='[City].[Name]' type='nominal' />
      <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
      <column datatype='string' name='[Product]' role='dimension' type='nominal' />
      <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
      <column caption='Union' datatype='table' name='[__tableau_internal_object_id__].[_B54A270D555141FFB87D6435C2673257]' role='measure' type='quantitative' />
      <column-instance column='[COUNTRY]' derivation='None' name='[none:COUNTRY:nk]' pivot='key' type='nominal' />
      <column-instance column='[Product]' derivation='None' name='[none:Product:nk]' pivot='key' type='nominal' />
      <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
      <group caption='Action (COUNTRY)' hidden='true' name='[Action (COUNTRY)]' name-style='unqualified' user:auto-column='sheet_link'>
        <groupfilter function='crossjoin'>
          <groupfilter function='level-members' level='[COUNTRY]' />
        </groupfilter>
      </group>
      <group caption='Action (Product)' hidden='true' name='[Action (Product)]' name-style='unqualified' user:auto-column='sheet_link'>
        <groupfilter function='crossjoin'>
          <groupfilter function='level-members' level='[Product]' />
        </groupfilter>
      </group>
      <group caption='Action (YEAR(Year))' hidden='true' name='[Action (YEAR(Year))]' name-style='unqualified' user:auto-column='sheet_link'>
        <groupfilter function='crossjoin'>
          <groupfilter function='level-members' level='[yr:Year:ok]' />
        </groupfilter>
      </group>
      <drill-paths>
        <drill-path name='COUNTRY, CITY'>
          <field>[COUNTRY]</field>
          <field>[CITY]</field>
        </drill-path>
      </drill-paths>
      <extract _.fcp.VConnDownstreamExtractsWithWarnings.true...user-specific='false' count='-1' enabled='true' object-id='' units='records'>
        <connection access_mode='readonly' author-locale='en_US' class='hyper' dbname='C:/Users/Hp/AppData/Local/Temp/TableauTemp/#TableauTemp_1s1v1zr0jvq5z015bwgnc0hy2zhg.hyper' default-settings='hyper' schema='Extract' sslmode='' tablename='Extract' update-time='12/15/2025 05:21:02 AM' username='tableau_internal_user'>
          <relation name='Extract' table='[Extract].[Extract]' type='table'>
            <columns>
              <column datatype='date' date-parse-format='yyyy' name='Year' />
            </columns>
          </relation>
          <metadata-records>
            <metadata-record class='column'>
              <remote-name>QUANTITYORDERED</remote-name>
              <remote-type>20</remote-type>
              <local-name>[QUANTITYORDERED]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>QUANTITYORDERED</remote-alias>
              <ordinal>0</ordinal>
              <family>Union</family>
              <local-type>integer</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>32</approx-count>
              <contains-null>true</contains-null>
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>PRICEEACH</remote-name>
              <remote-type>5</remote-type>
              <local-name>[PRICEEACH]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>PRICEEACH</remote-alias>
              <ordinal>1</ordinal>
              <family>Union</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>551</approx-count>
              <contains-null>true</contains-null>
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>SALES</remote-name>
              <remote-type>5</remote-type>
              <local-name>[SALES]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>SALES</remote-alias>
              <ordinal>2</ordinal>
              <family>Union</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>1222</approx-count>
              <contains-null>true</contains-null>
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>Year</remote-name>
              <remote-type>7</remote-type>
              <local-name>[Year]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>Year</remote-alias>
              <ordinal>3</ordinal>
              <family>Union</family>
              <local-type>date</local-type>
              <aggregation>Year</aggregation>
              <contains-null>true</contains-null>
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>Product</remote-name>
              <remote-type>129</remote-type>
              <local-name>[Product]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>Product</remote-alias>
              <ordinal>4</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>7</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>CUSTOMERNAME</remote-name>
              <remote-type>129</remote-type>
              <local-name>[CUSTOMERNAME]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>CUSTOMERNAME</remote-alias>
              <ordinal>5</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>85</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>CITY</remote-name>
              <remote-type>129</remote-type>
              <local-name>[CITY]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>CITY</remote-alias>
              <ordinal>6</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>67</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>COUNTRY</remote-name>
              <remote-type>129</remote-type>
              <local-name>[COUNTRY]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>COUNTRY</remote-alias>
              <ordinal>7</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>19</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>FullName</remote-name>
              <remote-type>129</remote-type>
              <local-name>[FullName]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>FullName</remote-alias>
              <ordinal>8</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>85</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>Tax</remote-name>
              <remote-type>5</remote-type>
              <local-name>[Tax]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>Tax</remote-alias>
              <ordinal>9</ordinal>
              <family>Union</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>1222</approx-count>
              <contains-null>true</contains-null>
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>Profit</remote-name>
              <remote-type>5</remote-type>
              <local-name>[Profit]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>Profit</remote-alias>
              <ordinal>10</ordinal>
              <family>Union</family>
              <local-type>real</local-type>
              <aggregation>Sum</aggregation>
              <approx-count>1222</approx-count>
              <contains-null>true</contains-null>
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>Sheet</remote-name>
              <remote-type>129</remote-type>
              <local-name>[Sheet]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>Sheet</remote-alias>
              <ordinal>11</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>2</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
            <metadata-record class='column'>
              <remote-name>Table Name</remote-name>
              <remote-type>129</remote-type>
              <local-name>[Table Name]</local-name>
              <parent-name>[Extract]</parent-name>
              <remote-alias>Table Name</remote-alias>
              <ordinal>12</ordinal>
              <family>Union</family>
              <local-type>string</local-type>
              <aggregation>Count</aggregation>
              <approx-count>2</approx-count>
              <contains-null>true</contains-null>
              <collation flag='1' name='LEN_RIN_S2' />
              <object-id>[_B54A270D555141FFB87D6435C2673257]</object-id>
            </metadata-record>
          </metadata-records>
        </connection>
      </extract>
      <layout dim-ordering='alphabetic' measure-ordering='alphabetic' show-structure='true' />
      <style>
        <style-rule element='mark'>
          <encoding attr='color' field='[none:Product:nk]' type='palette'>
            <map to='#4e79a7'>
              <bucket>&quot;Classic Cars&quot;</bucket>
            </map>
            <map to='#59a14f'>
              <bucket>&quot;Trains&quot;</bucket>
            </map>
            <map to='#76b7b2'>
              <bucket>&quot;Ships&quot;</bucket>
            </map>
            <map to='#b07aa1'>
              <bucket>&quot;Vintage Cars&quot;</bucket>
            </map>
            <map to='#e15759'>
              <bucket>&quot;Planes&quot;</bucket>
            </map>
            <map to='#edc948'>
              <bucket>&quot;Trucks and Buses&quot;</bucket>
            </map>
            <map to='#f28e2b'>
              <bucket>&quot;Motorcycles&quot;</bucket>
            </map>
          </encoding>
          <encoding attr='color' field='[none:COUNTRY:nk]' type='palette'>
            <map to='#499894'>
              <bucket>&quot;Ireland&quot;</bucket>
            </map>
            <map to='#4e79a7'>
              <bucket>&quot;Australia&quot;</bucket>
            </map>
            <map to='#59a14f'>
              <bucket>&quot;Denmark&quot;</bucket>
            </map>
            <map to='#79706e'>
              <bucket>&quot;Philippines&quot;</bucket>
            </map>
            <map to='#86bcb6'>
              <bucket>&quot;Italy&quot;</bucket>
            </map>
            <map to='#8cd17d'>
              <bucket>&quot;Finland&quot;</bucket>
            </map>
            <map to='#9d7660'>
              <bucket>&quot;USA&quot;</bucket>
            </map>
            <map to='#a0cbe8'>
              <bucket>&quot;Austria&quot;</bucket>
            </map>
            <map to='#b07aa1'>
              <bucket>&quot;Switzerland&quot;</bucket>
            </map>
            <map to='#b6992d'>
              <bucket>&quot;France&quot;</bucket>
            </map>
            <map to='#bab0ac'>
              <bucket>&quot;Singapore&quot;</bucket>
            </map>
            <map to='#d37295'>
              <bucket>&quot;Spain&quot;</bucket>
            </map>
            <map to='#d4a6c8'>
              <bucket>&quot;UK&quot;</bucket>
            </map>
            <map to='#e15759'>
              <bucket>&quot;Japan&quot;</bucket>
            </map>
            <map to='#f1ce63'>
              <bucket>&quot;Germany&quot;</bucket>
            </map>
            <map to='#f28e2b'>
              <bucket>&quot;Belgium&quot;</bucket>
            </map>
            <map to='#fabfd2'>
              <bucket>&quot;Sweden&quot;</bucket>
            </map>
            <map to='#ff9d9a'>
              <bucket>&quot;Norway&quot;</bucket>
            </map>
            <map to='#ffbe7d'>
              <bucket>&quot;Canada&quot;</bucket>
            </map>
          </encoding>
        </style-rule>
      </style>
      <semantic-values>
        <semantic-value key='[Country].[Name]' value='&quot;India&quot;' />
      </semantic-values>
      <object-graph>
        <objects>
          <object caption='Union' id='_B54A270D555141FFB87D6435C2673257'>
            <properties context=''>
              <relation all='true' name='Union' type='union'>
                <columns header='yes'>
                  <column datatype='integer' name='QUANTITYORDERED' />
                  <column datatype='real' name='PRICEEACH' />
                  <column datatype='real' name='SALES' />
                  <column datatype='date' date-parse-format='yyyy' name='Year' />
                  <column datatype='string' name='Product' />
                  <column datatype='string' name='CUSTOMERNAME' />
                  <column datatype='string' name='CITY' />
                  <column datatype='string' name='COUNTRY' />
                  <column datatype='string' name='FullName' />
                  <column datatype='real' name='Tax' />
                  <column datatype='real' name='Profit' />
                  <column datatype='string' name='Sheet' />
                  <column datatype='string' name='Table Name' />
                </columns>
                <relation connection='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4' name='Sheet1' table='[Sheet1$]' type='table'>
                  <columns gridOrigin='A1:K235:no:A1:K235:0' header='yes' outcome='6'>
                    <column datatype='integer' name='QUANTITYORDERED' ordinal='0' />
                    <column datatype='real' name='PRICEEACH' ordinal='1' />
                    <column datatype='real' name='SALES' ordinal='2' />
                    <column datatype='integer' name='Year' ordinal='3' />
                    <column datatype='string' name='Product' ordinal='4' />
                    <column datatype='string' name='CUSTOMERNAME' ordinal='5' />
                    <column datatype='string' name='CITY' ordinal='6' />
                    <column datatype='string' name='COUNTRY' ordinal='7' />
                    <column datatype='string' name='FullName' ordinal='8' />
                    <column datatype='real' name='Tax' ordinal='9' />
                    <column datatype='real' name='Profit' ordinal='10' />
                  </columns>
                </relation>
                <relation connection='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4' name='Sheet2' table='[Sheet2$]' type='table'>
                  <columns gridOrigin='A1:K1346:no:A1:K1346:0' header='yes' outcome='6'>
                    <column datatype='integer' name='QUANTITYORDERED' ordinal='0' />
                    <column datatype='real' name='PRICEEACH' ordinal='1' />
                    <column datatype='real' name='SALES' ordinal='2' />
                    <column datatype='integer' name='Year' ordinal='3' />
                    <column datatype='string' name='Product' ordinal='4' />
                    <column datatype='string' name='CUSTOMERNAME' ordinal='5' />
                    <column datatype='string' name='CITY' ordinal='6' />
                    <column datatype='string' name='COUNTRY' ordinal='7' />
                    <column datatype='string' name='FullName' ordinal='8' />
                    <column datatype='real' name='Tax' ordinal='9' />
                    <column datatype='real' name='Profit' ordinal='10' />
                  </columns>
                </relation>
                <relation connection='excel-direct.0j8b1kp1svt6171cz9mri04c7xi4' name='Sheet3' table='[Sheet3$]' type='table'>
                  <columns gridOrigin='A1:K1001:no:A1:K1001:0' header='yes' outcome='6'>
                    <column datatype='integer' name='QUANTITYORDERED' ordinal='0' />
                    <column datatype='real' name='PRICEEACH' ordinal='1' />
                    <column datatype='real' name='SALES' ordinal='2' />
                    <column datatype='integer' name='Year' ordinal='3' />
                    <column datatype='string' name='Product' ordinal='4' />
                    <column datatype='string' name='CUSTOMERNAME' ordinal='5' />
                    <column datatype='string' name='CITY' ordinal='6' />
                    <column datatype='string' name='COUNTRY' ordinal='7' />
                    <column datatype='string' name='FullName' ordinal='8' />
                    <column datatype='real' name='Tax' ordinal='9' />
                    <column datatype='real' name='Profit' ordinal='10' />
                  </columns>
                </relation>
              </relation>
            </properties>
            <properties context='extract'>
              <relation name='Extract' table='[Extract].[Extract]' type='table'>
                <columns>
                  <column datatype='date' date-parse-format='yyyy' name='Year' />
                </columns>
              </relation>
            </properties>
          </object>
        </objects>
      </object-graph>
    </datasource>
  </datasources>
  <mapsources>
    <mapsource name='Tableau' />
  </mapsources>
  <actions>
    <action caption='Filter1' name='[Action1_C9B72647D065433DA89FE81FCFD99BA7]'>
      <activation type='on-hover' />
      <source dashboard='Dashboard 1' type='sheet' />
      <command command='tsc:tsl-filter'>
        <param name='special-fields' value='all' />
        <param name='target' value='Dashboard 1' />
      </command>
    </action>
    <action caption='Browse ' name='[Action2_D4234F14F8F046678B86B39B2C3F1B52]'>
      <source dashboard='Dashboard 1' type='sheet' worksheet='Sheet 3' />
      <link caption='' expression='https://en.wikipedia.org/wiki/&lt;[COUNTRY]&gt;' />
    </action>
    <datasources>
      <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
    </datasources>
    <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
      <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
    </datasource-dependencies>
  </actions>
  <worksheets>
    <worksheet name='Sheet 1'>
      <layout-options>
        <title>
          <formatted-text>
            <run bold='true' fontname='Viner Hand ITC'>Relationship between Year and Sales </run>
          </formatted-text>
        </title>
      </layout-options>
      <table>
        <view>
          <datasources>
            <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
          </datasources>
          <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
            <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
            <column datatype='string' name='[Product]' role='dimension' type='nominal' />
            <column datatype='real' name='[SALES]' role='measure' type='quantitative' />
            <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
            <column-instance column='[SALES]' derivation='Sum' name='[sum:SALES:qk]' pivot='key' type='quantitative' />
            <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]'>
            <groupfilter function='member' level='[COUNTRY]' member='&quot;Sweden&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]'>
            <groupfilter function='member' level='[Product]' member='&quot;Trucks and Buses&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[yr:Year:ok]'>
            <groupfilter function='union' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate'>
              <groupfilter function='member' level='[yr:Year:ok]' member='2003' />
              <groupfilter function='member' level='[yr:Year:ok]' member='2004' />
              <groupfilter function='member' level='[yr:Year:ok]' member='2005' />
            </groupfilter>
          </filter>
          <slices>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[yr:Year:ok]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style />
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
          </pane>
        </panes>
        <rows>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]</rows>
        <cols>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[yr:Year:ok]</cols>
      </table>
      <simple-id uuid='{3BDA1698-0DD7-43EC-A8CA-E1E86F130F70}' />
    </worksheet>
    <worksheet name='Sheet 2'>
      <layout-options>
        <title>
          <formatted-text>
            <run bold='true' fontname='Viner Hand ITC'>Relationship between  Product and Sales </run>
          </formatted-text>
        </title>
      </layout-options>
      <table>
        <view>
          <datasources>
            <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
          </datasources>
          <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
            <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
            <column datatype='string' name='[Product]' role='dimension' type='nominal' />
            <column datatype='real' name='[SALES]' role='measure' type='quantitative' />
            <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
            <column-instance column='[COUNTRY]' derivation='None' name='[none:COUNTRY:nk]' pivot='key' type='nominal' />
            <column-instance column='[Product]' derivation='None' name='[none:Product:nk]' pivot='key' type='nominal' />
            <column-instance column='[SALES]' derivation='Sum' name='[sum:SALES:qk]' pivot='key' type='quantitative' />
            <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]'>
            <groupfilter function='member' level='[COUNTRY]' member='&quot;Sweden&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]'>
            <groupfilter function='member' level='[yr:Year:ok]' member='2004' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]'>
            <groupfilter function='level-members' level='[none:COUNTRY:nk]' user:ui-enumeration='all' user:ui-marker='enumerate' />
          </filter>
          <slices>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style />
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
            <encodings>
              <color column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]' />
            </encodings>
          </pane>
        </panes>
        <rows>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]</rows>
        <cols>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]</cols>
      </table>
      <simple-id uuid='{78E42DEE-AEFA-4F1F-9203-CB066BB06FA6}' />
    </worksheet>
    <worksheet name='Sheet 3'>
      <layout-options>
        <title>
          <formatted-text>
            <run bold='true' fontname='Viner Hand ITC'>Realtionship between Country and Sales</run>
          </formatted-text>
        </title>
      </layout-options>
      <table>
        <view>
          <datasources>
            <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
          </datasources>
          <mapsources>
            <mapsource name='Tableau' />
          </mapsources>
          <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
            <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
            <column datatype='string' name='[Product]' role='dimension' type='nominal' />
            <column datatype='real' name='[SALES]' role='measure' type='quantitative' />
            <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
            <column-instance column='[COUNTRY]' derivation='None' name='[none:COUNTRY:nk]' pivot='key' type='nominal' />
            <column-instance column='[SALES]' derivation='Sum' name='[sum:SALES:qk]' pivot='key' type='quantitative' />
            <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]'>
            <groupfilter function='member' level='[Product]' member='&quot;Trucks and Buses&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]'>
            <groupfilter function='member' level='[yr:Year:ok]' member='2004' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <slices>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='axis'>
            <encoding attr='space' class='0' field='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Longitude (generated)]' field-type='quantitative' max='19919846.337594777' min='-14210380.411973551' projection='EPSG:3857' range-type='fixed' scope='cols' type='space' />
            <encoding attr='space' class='0' field='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Latitude (generated)]' field-type='quantitative' max='18234553.623046815' min='-10164273.42028876' projection='EPSG:3857' range-type='fixed' scope='rows' type='space' />
          </style-rule>
          <style-rule element='map'>
            <format attr='washout' value='0.0' />
          </style-rule>
        </style>
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
            <encodings>
              <color column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' />
              <lod column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' />
              <size column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]' />
            </encodings>
          </pane>
        </panes>
        <rows>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Latitude (generated)]</rows>
        <cols>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Longitude (generated)]</cols>
      </table>
      <simple-id uuid='{E7DA1BE2-7269-4327-AD52-7BD128CEDCF6}' />
    </worksheet>
    <worksheet name='Sheet 4'>
      <layout-options>
        <title>
          <formatted-text>
            <run fontcolor='#8cd17d' fontname='Viner Hand ITC' fontsize='12'>Total Sales </run>
          </formatted-text>
        </title>
      </layout-options>
      <table>
        <view>
          <datasources>
            <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
          </datasources>
          <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
            <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
            <column datatype='string' name='[Product]' role='dimension' type='nominal' />
            <column datatype='real' name='[SALES]' role='measure' type='quantitative' />
            <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
            <column-instance column='[SALES]' derivation='Sum' name='[sum:SALES:qk]' pivot='key' type='quantitative' />
            <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]'>
            <groupfilter function='member' level='[COUNTRY]' member='&quot;Sweden&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]'>
            <groupfilter function='member' level='[Product]' member='&quot;Trucks and Buses&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]'>
            <groupfilter function='member' level='[yr:Year:ok]' member='2004' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <slices>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='worksheet'>
            <format attr='color' value='#1b1b1b' />
            <format attr='font-family' value='Tw Cen MT Condensed Extra Bold' />
            <format attr='font-size' value='14' />
            <format attr='font-weight' value='bold' />
          </style-rule>
          <style-rule element='title'>
            <format attr='font-size' value='16' />
            <format attr='font-weight' value='bold' />
            <format attr='font-family' value='Tableau Bold' />
            <format attr='color' value='#000000' />
          </style-rule>
        </style>
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
            <encodings>
              <text column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]' />
            </encodings>
            <style>
              <style-rule element='mark'>
                <format attr='mark-labels-show' value='true' />
                <format attr='mark-labels-cull' value='true' />
              </style-rule>
            </style>
          </pane>
        </panes>
        <rows />
        <cols />
      </table>
      <simple-id uuid='{71DC264C-719A-449D-9661-9209463C2160}' />
    </worksheet>
    <worksheet name='Sheet 5'>
      <layout-options>
        <title>
          <formatted-text>
            <run bold='true' fontcolor='#8cd17d' fontname='Viner Hand ITC' fontsize='11'>Total Taxs </run>
          </formatted-text>
        </title>
      </layout-options>
      <table>
        <view>
          <datasources>
            <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
          </datasources>
          <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
            <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
            <column datatype='string' name='[Product]' role='dimension' type='nominal' />
            <column datatype='real' name='[Tax]' role='measure' type='quantitative' />
            <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
            <column-instance column='[Tax]' derivation='Sum' name='[sum:Tax:qk]' pivot='key' type='quantitative' />
            <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]'>
            <groupfilter function='member' level='[COUNTRY]' member='&quot;Sweden&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]'>
            <groupfilter function='member' level='[Product]' member='&quot;Trucks and Buses&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]'>
            <groupfilter function='member' level='[yr:Year:ok]' member='2004' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <slices>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='header'>
            <format attr='color' data-class='subtotal' value='#b6992d' />
          </style-rule>
          <style-rule element='worksheet'>
            <format attr='font-family' value='Tw Cen MT Condensed Extra Bold' />
            <format attr='font-size' value='14' />
            <format attr='font-weight' value='bold' />
          </style-rule>
        </style>
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
            <encodings>
              <text column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:Tax:qk]' />
            </encodings>
            <style>
              <style-rule element='mark'>
                <format attr='mark-labels-show' value='true' />
                <format attr='mark-labels-cull' value='true' />
              </style-rule>
            </style>
          </pane>
        </panes>
        <rows />
        <cols />
      </table>
      <simple-id uuid='{98D01F02-7491-43D8-BBA7-968C52D6A2EB}' />
    </worksheet>
    <worksheet name='Sheet 6'>
      <layout-options>
        <title>
          <formatted-text>
            <run bold='true' fontcolor='#8cd17d' fontname='Viner Hand ITC' fontsize='12'>Total Profit</run>
          </formatted-text>
        </title>
      </layout-options>
      <table>
        <view>
          <datasources>
            <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
          </datasources>
          <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
            <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
            <column datatype='string' name='[Product]' role='dimension' type='nominal' />
            <column datatype='real' name='[Profit]' role='measure' type='quantitative' />
            <column datatype='date' datatype-customized='true' name='[Year]' role='dimension' type='ordinal' />
            <column-instance column='[Profit]' derivation='Sum' name='[sum:Profit:qk]' pivot='key' type='quantitative' />
            <column-instance column='[Year]' derivation='Year' name='[yr:Year:ok]' pivot='key' type='ordinal' />
          </datasource-dependencies>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]'>
            <groupfilter function='member' level='[COUNTRY]' member='&quot;Sweden&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]'>
            <groupfilter function='member' level='[Product]' member='&quot;Trucks and Buses&quot;' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <filter class='categorical' column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]'>
            <groupfilter function='member' level='[yr:Year:ok]' member='2004' user:ui-action-filter='[Action1_C9B72647D065433DA89FE81FCFD99BA7]' user:ui-domain='database' user:ui-enumeration='inclusive' user:ui-marker='enumerate' />
          </filter>
          <slices>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (YEAR(Year))]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (Product)]</column>
            <column>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[Action (COUNTRY)]</column>
          </slices>
          <aggregation value='true' />
        </view>
        <style>
          <style-rule element='worksheet'>
            <format attr='font-family' value='Tw Cen MT Condensed Extra Bold' />
            <format attr='font-size' value='16' />
            <format attr='font-weight' value='bold' />
          </style-rule>
        </style>
        <panes>
          <pane selection-relaxation-option='selection-relaxation-allow'>
            <view>
              <breakdown value='auto' />
            </view>
            <mark class='Automatic' />
            <encodings>
              <text column='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:Profit:qk]' />
            </encodings>
            <style>
              <style-rule element='mark'>
                <format attr='mark-labels-show' value='true' />
                <format attr='mark-labels-cull' value='true' />
              </style-rule>
            </style>
          </pane>
        </panes>
        <rows />
        <cols />
      </table>
      <simple-id uuid='{59B91759-6C4D-4B47-9BF6-5734A2249D0F}' />
    </worksheet>
  </worksheets>
  <dashboards>
    <dashboard enable-sort-zone-taborder='true' name='Dashboard 1'>
      <style>
        <style-rule element='dash-subtitle'>
          <format attr='background-color' value='#f6eee3' />
        </style-rule>
      </style>
      <size maxheight='760' maxwidth='1600' minheight='660' minwidth='100' sizing-mode='range' />
      <datasources>
        <datasource caption='Union (Dataset)' name='federated.0tbuvgo12w9jpf1avuxpu1i7938s' />
      </datasources>
      <datasource-dependencies datasource='federated.0tbuvgo12w9jpf1avuxpu1i7938s'>
        <column datatype='string' name='[COUNTRY]' role='dimension' semantic-role='[Country].[ISO3166_2]' type='nominal' />
        <column-instance column='[COUNTRY]' derivation='None' name='[none:COUNTRY:nk]' pivot='key' type='nominal' />
      </datasource-dependencies>
      <zones>
        <zone h='100000' id='2' type-v2='layout-basic' w='100000' x='0' y='0'>
          <zone h='97852' id='8' param='horz' type-v2='layout-flow' w='98996' x='502' y='1074'>
            <zone h='97852' id='6' type-v2='layout-basic' w='88965' x='502' y='1074'>
              <zone h='16746' id='1' name='Sheet 4' w='23378' x='502' y='1074'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='16746' id='3' name='Sheet 5' w='23553' x='23880' y='1074'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='16746' id='4' name='Sheet 6' w='42034' x='47433' y='1074'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='81106' id='5' name='Sheet 2' w='23378' x='502' y='17820'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='81106' id='11' name='Sheet 1' w='23553' x='23880' y='17820'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='81106' id='12' name='Sheet 3' w='42034' x='47433' y='17820'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
            </zone>
            <zone fixed-size='160' h='97852' id='7' is-fixed='true' param='vert' type-v2='layout-flow' w='10031' x='89467' y='1074'>
              <zone h='29395' id='9' name='Sheet 2' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' type-v2='filter' values='cascading' w='10031' x='89467' y='1074'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='18121' id='10' name='Sheet 2' pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]' type-v2='color' w='10031' x='89467' y='30469'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='20940' id='13' name='Sheet 3' pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]' type-v2='size' w='10031' x='89467' y='48590'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
              <zone h='29396' id='14' name='Sheet 3' pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' type-v2='color' w='10031' x='89467' y='69530'>
                <zone-style>
                  <format attr='border-color' value='#000000' />
                  <format attr='border-style' value='none' />
                  <format attr='border-width' value='0' />
                  <format attr='margin' value='4' />
                </zone-style>
              </zone>
            </zone>
          </zone>
          <zone-style>
            <format attr='border-color' value='#000000' />
            <format attr='border-style' value='none' />
            <format attr='border-width' value='0' />
            <format attr='margin' value='8' />
          </zone-style>
        </zone>
      </zones>
      <devicelayouts>
        <devicelayout name='Phone'>
          <zones>
            <zone h='100000' id='2' type-v2='layout-basic' w='100000' x='0' y='0'>
              <zone h='97890' id='8' param='horz' type-v2='layout-flow' w='98996' x='502' y='1055'>
                <zone h='97890' id='6' type-v2='layout-basic' w='88965' x='502' y='1055'>
                  <zone h='16755' id='1' name='Sheet 4' w='23381' x='502' y='1055'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='16755' id='3' name='Sheet 5' w='23552' x='23883' y='1055'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='16755' id='4' name='Sheet 6' w='42032' x='47435' y='1055'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='81135' id='5' name='Sheet 2' w='23381' x='502' y='17810'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='81135' id='11' name='Sheet 1' w='23552' x='23883' y='17810'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='81135' id='12' name='Sheet 3' w='42032' x='47435' y='17810'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                </zone>
                <zone fixed-size='160' h='97890' id='7' is-fixed='true' param='vert' type-v2='layout-flow' w='10031' x='89467' y='1055'>
                  <zone h='28364' id='9' name='Sheet 2' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' type-v2='filter' values='cascading' w='10031' x='89467' y='1055'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='23351' id='10' name='Sheet 2' pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]' type-v2='color' w='10031' x='89467' y='29419'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='17810' id='13' name='Sheet 3' pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]' type-v2='size' w='10031' x='89467' y='52770'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                  <zone h='28365' id='14' name='Sheet 3' pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' type-v2='color' w='10031' x='89467' y='70580'>
                    <zone-style>
                      <format attr='border-color' value='#000000' />
                      <format attr='border-style' value='none' />
                      <format attr='border-width' value='0' />
                      <format attr='margin' value='4' />
                    </zone-style>
                  </zone>
                </zone>
              </zone>
              <zone-style>
                <format attr='border-color' value='#000000' />
                <format attr='border-style' value='none' />
                <format attr='border-width' value='0' />
                <format attr='margin' value='8' />
              </zone-style>
            </zone>
          </zones>
        </devicelayout>
      </devicelayouts>
      <simple-id uuid='{E27BE094-F191-4FC1-910F-C02924A0E5A4}' />
    </dashboard>
  </dashboards>
  <windows saved-dpi-scale-factor='1.25' source-height='37'>
    <window class='worksheet' name='Sheet 1'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='2147483647'>
            <card type='title' />
          </strip>
        </edge>
      </cards>
      <viewpoint>
        <zoom type='entire-view' />
        <highlight>
          <color-one-way>
            <field>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[yr:Year:ok]</field>
          </color-one-way>
        </highlight>
      </viewpoint>
      <simple-id uuid='{1E89521B-AF86-4EAE-B276-FBF291CE4BE4}' />
    </window>
    <window class='worksheet' name='Sheet 2'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='2147483647'>
            <card type='title' />
          </strip>
        </edge>
        <edge name='right'>
          <strip size='160'>
            <card param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' type='filter' values='cascading' />
            <card pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]' type='color' />
          </strip>
        </edge>
      </cards>
      <viewpoint>
        <highlight>
          <color-one-way>
            <field>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]</field>
            <field>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]</field>
          </color-one-way>
        </highlight>
      </viewpoint>
      <simple-id uuid='{F3DFFE65-63D6-4C98-8D97-D9BAFA345A7F}' />
    </window>
    <window class='worksheet' name='Sheet 3'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='2147483647'>
            <card type='title' />
          </strip>
        </edge>
        <edge name='right'>
          <strip size='160'>
            <card pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[sum:SALES:qk]' type='size' />
            <card pane-specification-id='0' param='[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]' type='color' />
          </strip>
        </edge>
      </cards>
      <viewpoint>
        <highlight>
          <color-one-way>
            <field>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]</field>
          </color-one-way>
        </highlight>
      </viewpoint>
      <simple-id uuid='{536DA34B-29F8-4663-86AE-AABF0F06E554}' />
    </window>
    <window class='worksheet' name='Sheet 4'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='2147483647'>
            <card type='title' />
          </strip>
        </edge>
      </cards>
      <simple-id uuid='{EB68C8F2-9DCC-4292-A418-B47ADCFA3D33}' />
    </window>
    <window class='worksheet' name='Sheet 5'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='2147483647'>
            <card type='title' />
          </strip>
        </edge>
      </cards>
      <simple-id uuid='{C2F85C20-E190-4BD0-B391-1F96A77DA2A4}' />
    </window>
    <window class='worksheet' name='Sheet 6'>
      <cards>
        <edge name='left'>
          <strip size='160'>
            <card type='pages' />
            <card type='filters' />
            <card type='marks' />
          </strip>
        </edge>
        <edge name='top'>
          <strip size='2147483647'>
            <card type='columns' />
          </strip>
          <strip size='2147483647'>
            <card type='rows' />
          </strip>
          <strip size='2147483647'>
            <card type='title' />
          </strip>
        </edge>
      </cards>
      <simple-id uuid='{945614E2-F998-4C04-9F5B-C9BFEF85A11F}' />
    </window>
    <window class='dashboard' maximized='true' name='Dashboard 1'>
      <viewpoints>
        <viewpoint name='Sheet 1'>
          <zoom type='entire-view' />
        </viewpoint>
        <viewpoint name='Sheet 2'>
          <zoom type='entire-view' />
          <highlight>
            <color-one-way>
              <field>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:Product:nk]</field>
            </color-one-way>
          </highlight>
        </viewpoint>
        <viewpoint name='Sheet 3'>
          <zoom type='entire-view' />
          <highlight>
            <color-one-way>
              <field>[federated.0tbuvgo12w9jpf1avuxpu1i7938s].[none:COUNTRY:nk]</field>
            </color-one-way>
          </highlight>
        </viewpoint>
        <viewpoint name='Sheet 4' />
        <viewpoint name='Sheet 5' />
        <viewpoint name='Sheet 6' />
      </viewpoints>
      <active id='5' />
      <device-preview visible='true' />
      <grid grid-overlay-mode='on' />
      <simple-id uuid='{05B5D11C-3B37-49AD-BDA9-A6F5635CF04F}' />
    </window>
  </windows>
  <thumbnails>
    <thumbnail height='192' name='Dashboard 1' width='192'>
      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
    </thumbnail>
    <thumbnail height='192' name='Sheet 1' width='192'>
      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
    </thumbnail>
    <thumbnail height='192' name='Sheet 2' width='192'>
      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
    </thumbnail>
    <thumbnail height='192' name='Sheet 3' width='192'>
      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
    </thumbnail>
    <thumbnail height='29' name='Sheet 4' width='124'>
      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
      AAAAAElFTkSuQmCC
    </thumbnail>
    <thumbnail height='29' name='Sheet 5' width='104'>
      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
    </thumbnail>
    <thumbnail height='34' name='Sheet 6' width='144'>
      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
    </thumbnail>
  </thumbnails>
</workbook>
