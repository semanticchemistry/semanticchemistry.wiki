# CHEMINF Examples

This page lists examples of CHEMINF use. To resolve what one of those cryptic CHEMINF_00xxxx links, you can just open the full URI in a webbrowser. For example, CHEMINF_000111 has the full URL http://semanticscience.org/resource/CHEMINF_000111. See [this blog post](http://chem-bla-ics.blogspot.com/2010/12/konqueror-web-shortcuts-for-cheminf.html) how to use this in the Konqueror web browser.

Here are some labels:

<table>
<tr><td><b>Resource</b></td><td><b>Label</b></td><td><b>Resource</b></td><td><b>Label</b></td></tr>
<tr><td>CHEMINF_000000</td><td>chemical entity</td><td>CHEMINF_000087</td><td>chemical quality</tr></td>
<tr><td>CHEMINF_000031</td><td>molecular entity</td><td>CHEMINF_000087</td><td>molecular entity quality</tr></td>
<tr><td>CHEMINF_000200</td><td>has attribute</tr></td>
<tr><td>IAO_0000136</td><td>is about</tr></td>
<tr><td>SIO_000300</td><td>has value</tr></td>
<tr><td>CHEMINF_000012</td><td>has value</tr></td>
<tr><td>CHEMINF_000113</td><td>InChI descriptor</tr></td>
<tr><td>CHEMINF_000018</td><td>SMILES descriptor</tr></td>
<tr><td>CHEMINF_000143</td><td>is descriptor of</tr></td>
<tr><td>CHEMINF_000230</td><td>composition</tr></td>
<tr><td>SIO_000008</td><td>has attribute</tr></td>
<tr><td>CHEMINF_000087</td><td>electronic descriptor</tr></td>
<tr><td>CHEMINF_000136</td><td>constitutional descriptor</tr></td>
</table>

## Define a file format (RDF/XML)

    <owl:Class rdf:about="&resource;CHEMINF_000111">
      <rdfs:label>CML format specification</rdfs:label>
      <rdfs:subClassOf rdf:resource="&resource;CHEMINF_000035"/>
      <dc:description>
        A CML (Chemical Markup Language) file is an XML-based
        representation of the atomic connectivity of a molecular
        entity.
      </dc:description>
    </owl:Class>

where &resource; := "http://semanticscience.org/resource/".

Note that for other formats, the URI for the resource must be changed.

## A molecule with an InChI (Turtle)

    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix cheminf: <http://semanticscience.org/resource/> .
    
    :Methane rdfs:subClassOf cheminf:CHEMINF_000000 ;
      rdfs:label "methane"@en ;
      cheminf:CHEMINF_000200 [
        a cheminf:CHEMINF_000113 ;
        cheminf:SIO_000300 "InChI=1/CH4/h1H4" .
      ] .

or as XML:

    <?xml version="1.0"?>
    <rdf:RDF xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
             xmlns:cheminf="http://semanticscience.org/resource/"
             xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
      <rdf:Description rdf:about="#Methane">
        <rdfs:subClassOf rdf:resource="http://semanticscience.org/resource/CHEMINF_000000" />
        <rdfs:label xml:lang="en">methane</rdfs:label>
        <cheminf:CHEMINF_000200>
          <cheminf:CHEMINF_000113>
            <cheminf:SIO_000300>InChI=1/CH4/h1H4</cheminf:SIO_000300>
          </cheminf:CHEMINF_000113>
        </cheminf:CHEMINF_000200>
      </rdf:Description>
    </rdf:RDF>

Used [here](http://rdf.openmolecules.net/) in RDF/XML format.

## Database Identifiers

<table>
<tr><td><b>Resource</b></td><td><b>Label</b></td></tr>
<tr><td>CHEMINF_000200</td><td>has attribute</td></tr>  
<tr><td>SIO_000300</td><td>has value</td></tr>
<tr><td>CHEMINF_000405</td><td>ChemSpider identifier</td></tr>
<tr><td>CHEMINF_000406</td><td>DrugBank identifier</td></tr>
<tr><td>CHEMINF_000407</td><td>ChEBI identifier</td></tr>
<tr><td>CHEMINF_000408</td><td>HMDB identifier</td></tr>
<tr><td>CHEMINF_000409</td><td>KEGG identifier</td></tr>
<tr><td>CHEMINF_000410</td><td>Wikipedia identifier</td></tr>
<tr><td>CHEMINF_000411</td><td>Reactome identifier</td></tr>
<tr><td>CHEMINF_000412</td><td>PubChem identifier</td></tr>
<tr><td>CHEMINF_000446</td><td>CAS number</td></tr>
<tr><td>CHEMINF_000447</td><td>EINECS No</td></tr>
</table>

To add a ChemSpider identifier:

    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix cheminf: <http://semanticscience.org/resource/> .
    
    :Methane rdfs:subClassOf cheminf:CHEMINF_000000 ;
      rdfs:label "methane"@en ;
      cheminf:CHEMINF_000200 [
        a cheminf:CHEMINF_000405 ;
        cheminf:SIO_000300 "2157" .
      ] .

To define a new identifier:

    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    
    :SOME_000001 ;
      rdfs:label "Some Identifier"@en ;
      dc:description "This is the identifier used by Some Database"@en ;
      rdfs:subClassOf cheminf:CHEMINF_000061 .

If the descriptor is about substances you can add that as restriction:

    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

    :SOME_000001 ;
      rdfs:label "Some Identifier"@en ;
      dc:description "This is the identifier used by Some Database"@en ;
      rdfs:subClassOf cheminf:CHEMINF_000061 ;
      rdfs:subClassOf [
        owl:Restriction [
          owl:onProperty obo:IAO_0000136 ;
          owl:someValuesFrom cheminf:CHEMINF_000266 .
        ]
      ]

## A molecule with an SMILES (Turtle)

    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix cheminf: <http://semanticscience.org/resource/> .
    
    :Methane rdfs:subClassOf cheminf:CHEMINF_000000 ;
      rdfs:label "methane"@en ;
      cheminf:CHEMINF_000200 [
        a cheminf:CHEMINF_000018 ;
        cheminf:SIO_000300 "C" .
      ] .

## Define a molecular QSAR descriptor

    <owl:Class rdf:about="&resource;CHEMINF_000240">
        <rdfs:label>size of largest aliphatic chain</rdfs:label>
        <rdfs:subClassOf rdf:resource="&resource;CHEMINF_000246"/>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="&resource;CHEMINF_000143"/>
                <owl:someValuesFrom rdf:resource="&resource;CHEMINF_000230"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="&obo;IAO_0000136"/>
                <owl:someValuesFrom rdf:resource="&obo;CHEBI#CHEBI_23367"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="&resource;CHEMINF_000012"/>
                <owl:someValuesFrom rdf:resource="&xsd;int"/>
            </owl:Restriction>
        </rdfs:subClassOf>
        <dc:description>The largest aliphatic chain size descriptor is a count descriptor that gives the integer length (number of atoms) in 
the largest unbranched chain of atoms that does not contain aromatic atoms, within a given molecular entity.</dc:description>
    </owl:Class>

## Define a molecular QSAR descriptor algorithm

A descriptor links to a descriptor (as above) via the OBI_0000299 ('has specified output') link.

    <owl:Class rdf:about="&resource;CHEMINF_001000">
      <rdfs:label>Atom Counting algorithm</rdfs:label>
      <owl:sameAs rdf:about="&chemoinformatics-algorithms;atomCount" />
      <owl:equivalentClass>
        <owl:Class>
          <owl:intersectionOf rdf:parseType="Collection">
            <rdf:Description rdf:about="&resource;CHEMINF_000450"/>
            <owl:Restriction>
              <owl:onProperty rdf:resource="&obo;OBI_0000299"/>
              <owl:someValuesFrom rdf:resource="&resource;CHEMINF_000263"/>
            </owl:Restriction>
          </owl:intersectionOf>
        </owl:Class>
      </owl:equivalentClass>
    </owl:Class>

## Define a molecular QSAR descriptor implementation

Note that an algorithm typically is part of a library, so that link is made here too.

    <owl:Class rdf:about="&resource;CDK_000001">
      <rdfs:label>The Chemistry Development Kit Library</rdfs:label>
      <rdfs:subClassOf rdf:resource="&resource;CHEMINF_000342"/>
    </owl:Class>
    
    <owl:Class rdf:about="&resource;CDK_000100">
      <rdfs:label>org.openscience.cdk.qsar.descriptors.molecular.AtomCountDescriptor</rdfs:label>
        <owl:equivalentClass>
          <owl:Class>
            <owl:intersectionOf rdf:parseType="Collection">
              <rdf:Description rdf:about="&resource;CHEMINF_000451"/>
              <owl:Restriction>
                <owl:onProperty rdf:resource="&resource;CHEMINF_000047"/>
                <owl:someValuesFrom rdf:resource="&resource;CHEMINF_001000"/>
              </owl:Restriction>
            </owl:intersectionOf>
          </owl:Class>
        </owl:equivalentClass>
      <ro:part_of rdf:resource="CDK_000001" />
    </owl:Class>

## Define a calculated molecular QSAR descriptor value

## Remote method invocation of a SADI service

Usage of CHEMINF terms in a service ontology (lipinskiserviceontology.owl) to create RDF input used for a POST to a SADI service.

    <rdf:RDF xmlns="http://semanticscience.org/sadi/ontology/caffeine.rdf#"
      xmlns:so="http://semanticscience.org/sadi/ontology/lipinskiserviceontology.owl#"
      xmlns:owl="http://www.w3.org/2002/07/owl#"
      xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
      xmlns:sio="http://semanticscience.org/resource/"
      xmlns:xsd="http://www.w3.org/2001/XMLSchema#">
      <so:smilesmolecule
        rdf:about="http://semanticscience.org/sadi/ontology/caffeine.rdf#m">
        <sio:SIO_000008 rdf:resource="http://semanticscience.org/sadi/ontology/caffeine.rdf#msmiles"/>
      </so:smilesmolecule>
      <sio:CHEMINF_000018 rdf:about="http://semanticscience.org/sadi/ontology/caffeine.rdf#msmiles">
        <sio:SIO_000300 rdf:datatype="xsd:string">Cn1cnc2n(C)c(=O)n(C)c(=O)c12</sio:SIO_000300>
      </sio:CHEMINF_000018>
    </rdf:RDF>

## Properties

This is how a boiling point can be added (thinking of them as describing/identifying (to some extend) the comound):

    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
    @prefix cheminf: <http://semanticscience.org/resource/> .
    @prefix qudt: <http://qudt.org/vocab/unit#> .
    
    :Methane rdfs:subClassOf cheminf:CHEMINF_000000 ;
      rdfs:label "methane"@en ;
      cheminf:CHEMINF_000200 [
        a cheminf:CHEMINF_000347 ;
        cheminf:SIO_000300 "-164"^^qudt:DegreeCelsius .
      ] .