# Computational Cultural Publishing: Climate Emergency Sprint

FYI: These are workshop notes from the 21-13 May run as part of a cultural event in Linz, Austria. https://gateway.radical-openness.org/ - they cover some successful install notes and use of getpapers and ami. The notes will be written up in full and a follow on workshop will take place based in Malta on climate and migration as part of a summer school. The notes are from Open Climate Knowledge which is using the ContentMine software. https://github.com/OCKProject/climate    

## Overview

Slides https://docs.google.com/presentation/d/1tqnTvhSn4wOOudxaJhTnrinZB1WhgGAOCIlUmjy6GZQ/edit?usp=sharing

Open Climate Knowledge repo - https://github.com/OCKProject/climate 

Open Climate Knowledge GitHub project - https://github.com/OCKProject

How to install / kind of - See below

Workshop BigBlueRoom address - https://bbb.radical-openness.org/b/amr-2n6-nez

### Day 1 Thursday - 16:00-17:30 (what we'll cover)

 - Introductions 
 - Overview
 - Build up our 'climate questions'
     - Simon Worthington
         - Runaway Climate Change
         - % Climate research open access
     - Participant (or suggested topics we can work on together)
         - Terms
     - Participant - Adnan
         - Climate migration
         - What are the global effects of climate change on MENA migration
             - Desertifcation
             - Global Warming
             - Rise of Sea Level
             - Sea Temperature
             - Carbon Oxide
             - Conflict
             - Centreal Mediterrean Sea
             - North Africa
             - Sahara
             - Malta
             - Italy
             - Lampedusa
         - relationship between forced migration and climate emergency?
         - data mine climate explorer https://climexp.knmi.nl/start.cgi
     - Participant - Laura
         - Tipping points
 - get-papers (see if we can install and run) - https://github.com/ContentMine/getpapers
     - Using get-papers
         - Make repo (optional) directory
         - Make dictionary
 - Build dictionaries from questions - 
     - Look at existing one - runaway climate change https://github.com/OCKProject/climate/blob/master/dictionary/runaway.xml
     - How to build one - https://github.com/OCKProject/climate/blob/master/docs/methods.md
     - Using Wiki data - https://www.wikidata.org/

### Friday and earlier Saturday online help to get full system running

In bigblueroom

### Day 2 Saturday - 16:00-17:30

- Overview:
    - Review some Open Science resources
    - X-Sketchbook
    - recap getpapers
    - Run AMI and live demo creation of a dictionary (migration and climate change)
    - Look at Jupyter Notebook / Books
    - Computational Publishing
        - Research compendium - https://research-compendium.science/ 
        - o2r - https://o2r.info/
        - Popper - https://falsifiable.us/
    - Intro Wikiversity - preprints -  https://en.wikiversity.org/wiki/WikiJournal_Preprints/Cultural_Computational_Publishing:_A_Sprint
- Open Science - arts and humanities - Open Science / Open Scholarship / Open Research
    - LIBER Open Science skills - https://zenodo.org/record/3702401 https://twitter.com/LIBEReurope/status/1262719265217675266?s=20
    - DTU Digital History & Hermeneutics - https://twitter.com/dtu_dhh/status/1262685963433754626?s=20
    - Dariah EU - https://www.dariah.eu/
    - Open Methods / Dariah - https://openmethods.dariah.eu/
    - Tennant, Jon. “Open Science Is Just Science Done Right – Blockchain for Science.pptx”. figshare, November 5, 2018. https://doi.org/10.6084/m9.figshare.7296650.v1. Youtube https://youtu.be/DuOvwORp88U


> “…this contradiction in the academic project into sharp relief—universalist in principle and unequal in practice. Shadow Libraries is a study of that tension in the digital era.” 
> 
> Introduction, Shadow Libraries, Joe Karaganis, Open Access, MIT 2018. https://mitpress.mit.edu/books/shadow-libraries (see Open Access tab for download)
- XSketchbook
    - This is a concept put together with my Open Science Lab Ina Blümel to make a digital sketchbook like the sketchbook used in a architects studio practice, by a designer, or an artist.
        - Be able to past in any type of digital objects and make then citable
            - Social media
            - Media
            - Open Science
    - This workshop is a pre-pre-alpha of the XSketchbook - following on from workshop I will make a Jupyter Notebook and Wikiversity preprint
- run ami - install and run (way to complicated, will get help) See instructions below.
    - Europe Pub Med Central - https://europepmc.org/
    - Demo
    - Live demo dictionary 
- run a Jupyter Notebook
    - Add results of our questions into the Notebook
        - Very complex example Notebook - https://openclimatedata.net/
        - About Juypter Notebooks - https://docs.google.com/presentation/d/14rvBuo-4Wzn_EqS7QmrQXdYg9cRcUT6Rz_CFFfM4PmE/edit
        - Jupyter Books - https://jupyterbook.org/intro.html and emerging Eexecutalble Book https://executablebooks.org/en/latest/
- Computational publishing - https://research-compendium.science/
- Fill in the start of a Wikiversity preprint - https://en.wikiversity.org/wiki/WikiJournal_Preprints/Cultural_Computational_Publishing:_A_Sprint

### Links

OpenSay

Open energy Modelling 

### Other notes

### Installation and running

For installation:

* Setup a directory (e.g., on Desktop) called ContentMine
    * Add: dictionaries - make down cloning http://github.com/ContentMine/dictionaries into ContentMine
    * Add: software (make directory) clone https://github.com/petermr/ami-jars2 into software
    * Add: myprojectfolder (e.g., xsketchbook) mkdir xsketchbook
    * Add example project: clone http://github.com/petermr/tigr2ess in ContentMine

General - ContentMine - getpapers and AMI
* For all OS https://github.com/petermr/tigr2ess/blob/master/installation/INSTALLATION.md
* Unix/Linux https://github.com/petermr/tigr2ess/blob/master/installation/unix/INSTALLATION.md tested and works SW 21.5.2020

How to run the software:

#### get papers

* Inside myprojectfolder run ```getpapers --help``` for options
* Create a dictionary: note file name needs to stay the same as title

```
<?xml version="1.0" encoding="UTF-8"?>
<dictionary title="runaway">
	<desc>created from iterative word clouds in "runaway222" corpus </desc>
	<entry url="/wiki/Tipping_points_in_the_climate_system" name="Tipping point" term="tipping" wikidata="Q7808933" term.de="Kippelement"/>
	<entry url="/wiki/Greenhouse_effect" name="greenhouse effect" term="greenhouse" wikidata="Q41560" term.de="Treibhauseffekt"/>
	<entry url="/wiki/Runaway_greenhouse_effect" name="runaway" term="runaway" wikidata="Q4357041" term.de="Galoppierender Treibhauseffekt"/>
    <entry term="acceleration" name="acceleration"/>
    <entry term="anthropogenic " name="anthropogenic " wikidata="Q29169263" term.de="anthropogen"/>
    <entry term="feedback" name="feedback"/>
    <entry term="forcing" name="forcing"/>
    <entry term="model" name="model"/>
    <entry term="sea ice" name="sea ice"/>
    <entry term="atmospheric" name="atmospheric"/>
    <entry term="insolation" name="insolation"/>
    <entry term="agricultural" name="agricultural"/>
    <entry term="anthropocene" name="anthropocene"/>
    <entry term="ipcc" name="ipcc" wikidata="Q171183"/>
    <entry term="carbon cycle" name="carbon cycle"/>
    <entry term="arctic" name="arctic"/>
    <entry term="antarctic" name="antarctic"/>
</dictionary>
```

* run getpapers: $ ```getpapers --query 'runaway' --xml --outdir test5 --limit 10```
    * NB: script will generate directory if not existing
    * This will download papers from PMC as XML full test at a quality of 10

#### AMI

Inside myprojectfolder run  $ ```ami -p test1 search --dictionary country runaway.xml``` NB: dictionary title needs to be same as file name.

This will generate the table with your dictionary in it:

 <table class="table table-striped table-bordered table-hover" id="results">
    <thead>
     <tr>
      <th>articles</th>
      <th>bibliography</th>
      <th>dic:country</th>
      <th>dic:runaway</th>
      <th>word:frequencies</th>
     </tr>
    </thead>
    <tbody>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC6968565" target="separate" title="remote PDF on server">PMC6968565</a>
       <a href="PMC6968565/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Comparison of the performance of a chemiluminescence assay and an ELISA for detection of anti-GBM antibodies.">
         <i>titl: </i>Comparison of the performance ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="Objective: Autoantibodies to the α3 chain noncollagen 1 domain of type IV collagen (α3(IV)NC1) are a serological hallmark in the diagnosis of anti-glomerular basement membrane (GBM) disease. The objective of our study was to compare the performance of anti-glomerular basement membrane (GBM) antibody detection by chemiluminescence immunoassay (CIA) and by enzyme-linked immunosorbent assays (ELISAs).Methods: Sera from outpatients who were suspected to have anti-GBM disease and 31 patients with biopsy-proven anti-GBM disease were collected. Thirty normal controls were also included. All samples were tested for anti-GBM antibodies by CIA and commercial ELISA. The anti-GBM antibody-positive samples were confirmed by a homemade ELISA coated with recombinant human α3(IV)NC1.Results: Compared with detection of anti-GBM antibodies with ELISA, detection of anti-GBM antibodies with CIA showed a positivity agreement of 70% and a negativity agreement of 98.6%. Among the 4 patients with different results, the anti-GBM antibody detection by CIA was in agreement with the homemade ELISA coated with recombinant human α3(IV)NC1 and the clinical diagnosis. In 31 patients with anti-GBM disease, good agreement was achieved in the detection of anti-GBM antibodies with CIA, commercial ELISA and the homemade ELISA (100%, 100%). The AUC for CIA and commercial ELISA was 0.987 and 0.966, respectively.Conclusions: The detection of anti-GBM antibodies with CIA demonstrated good sensitivity and specificity and was in good agreement with our homemade ELISA, which seems better than the commercial ELISA in suspected anti-GBM disease patients. The three assays performed in parallel in the diagnosis of anti-GBM disease patients.">
         <i>abst: </i>Objective: Autoantibodies to t ...
        </span>
       </div>
      </td>
      <td>
       <div title="2">
        <span>
         <a href="http://en.wikipedia.org/wiki/China" target="separate">China</a> x 2
        </span>
        <br/>
       </div>
      </td>
      <td/>
      <td>
       <div title="9">
        <span>
         <a href="http://en.wikipedia.org/wiki/anti-GBM" target="separate">anti-GBM x 67</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/nephritis" target="separate">nephritis x 33</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/ELISA" target="separate">ELISA x 34</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/patients" target="separate">patients x 23</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Crescentic" target="separate">Crescentic x 32</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7160642" target="separate" title="remote PDF on server">PMC7160642</a>
       <a href="PMC7160642/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Virus cripples China refinery demand.">
         <i>titl: </i>Virus cripples China refinery ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="null">
         <i>abst: </i>null
        </span>
       </div>
      </td>
      <td>
       <div title="2">
        <span>
         <a href="http://en.wikipedia.org/wiki/China" target="separate">China</a> x 2
        </span>
        <br/>
       </div>
      </td>
      <td/>
      <td/>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7185022" target="separate" title="remote PDF on server">PMC7185022</a>
       <a href="PMC7185022/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Liquidity Backstops and Dynamic Debt Runs.">
         <i>titl: </i>Liquidity Backstops and Dynami ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="Liquidity backstops can mitigate runs. In this paper we develop a dynamic model of debt runs based on He and Xiong (2012) to identify, both conceptually and quantitatively, the value of a liquidity backstop for its run-mitigating role. For the purpose of identification, we focus on the municipal bond markets for variable rate demand obligations and auction rate securities. Based on the run episodes in these markets during the financial crisis of 2007-09 and the calibrated model, we find that the value of a liquidity backstop is about 14.5 basis points per annum. Our findings have important policy implications regarding the effectiveness of liquidity backstops in ameliorating problems of financial instability.">
         <i>abst: </i>Liquidity backstops can mitiga ...
        </span>
       </div>
      </td>
      <td>
       <div title="1">
        <span>
         <a href="http://en.wikipedia.org/wiki/Canada" target="separate">Canada</a>
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="40">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a> x 40
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="25">
        <span>
         <a href="http://en.wikipedia.org/wiki/markets" target="separate">markets x 29</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/&amp;lt;" target="separate">&amp;lt; x 28</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/ARS" target="separate">ARS x 126</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/market" target="separate">market x 63</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/creditors" target="separate">creditors x 41</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7188949" target="separate" title="remote PDF on server">PMC7188949</a>
       <a href="PMC7188949/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Fatigue Induced Changes in Muscle Strength and Gait Following Two Different Intensity, Energy Expenditure Matched Runs.">
         <i>titl: </i>Fatigue Induced Changes in Mus ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="Purpose:To investigate changes in hip and knee strength, kinematics, and running variability following two energy expenditure matched training runs; a medium intensity continuous run (MICR) and a high intensity interval training session (HIIT). Methods:Twenty (10 Females, 10 Males) healthy master class runners were recruited. Each participant completed the HIIT consisting of six repetitions of 800 m with a 1:1 work: rest ratio. The MICR duration was set to match energy expenditure of the HIIT session. Hip and knee muscular strength were examined pre and post both HIIT and MICR. Kinematics and running variability for hip and knee, along with spatiotemporal parameters were assessed at start and end of each run-type. Changes in variables were examined using both 2 × 2 ANOVAs with repeated measures and on an individual level when the change in a variable exceeded the minimum detectable change (MDC). Results:All strength measures exhibited significant reductions at the hip and knee (P &lt; 0.05) with time for both run-types; 12% following HIIT, 10.6% post MICR. Hip frontal plane kinematics increased post run for both maximum angle (P &lt; 0.001) and range of motion (P = 0.003). Runners exhibited increased running variability for nearly all variables, with the HIIT having a greater effect. Individual assessment revealed that not all runners were effected post run and that following HIIT more runners had reduced muscular strength, altered kinematics and increased running variability. Conclusion:Runners exhibited fatigue induced changes following typical training runs, which could potentially present risk of injury development. Group and individual assessment revealed different findings where the use of MDC is recommended over that of P-values.">
         <i>abst: </i>Purpose:To investigate changes ...
        </span>
       </div>
      </td>
      <td>
       <div title="3">
        <span>
         <a href="http://en.wikipedia.org/wiki/Canada" target="separate">Canada</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Greenland" target="separate">Greenland</a>
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="5">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a> x 5
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="22">
        <span>
         <a href="http://en.wikipedia.org/wiki/variability" target="separate">variability x 32</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/MICR." target="separate">MICR. x 30</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/time" target="separate">time x 22</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/post" target="separate">post x 29</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/MDC" target="separate">MDC x 40</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7189230" target="separate" title="remote PDF on server">PMC7189230</a>
       <a href="PMC7189230/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Simultaneous human intracerebral stimulation and HD-EEG, ground-truth for source localization methods.">
         <i>titl: </i>Simultaneous human intracerebr ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="Precisely localizing the sources of brain activity as recorded by EEG is a fundamental procedure and a major challenge for both research and clinical practice. Even though many methods and algorithms have been proposed, their relative advantages and limitations are still not well established. Moreover, these methods involve tuning multiple parameters, for which no principled way of selection exists yet. These uncertainties are emphasized due to the lack of ground-truth for their validation and testing. Here we present the Localize-MI dataset, which constitutes the first open dataset that comprises EEG recorded electrical activity originating from precisely known locations inside the brain of living humans. High-density EEG was recorded as single-pulse biphasic currents were delivered at intensities ranging from 0.1 to 5 mA through stereotactically implanted electrodes in diverse brain regions during pre-surgical evaluation of patients with drug-resistant epilepsy. The uses of this dataset range from the estimation of in vivo tissue conductivity to the development, validation and testing of forward and inverse solution methods.">
         <i>abst: </i>Precisely localizing the sourc ...
        </span>
       </div>
      </td>
      <td/>
      <td>
       <div title="6">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a> x 6
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="9">
        <span>
         <a href="http://en.wikipedia.org/wiki/. mA" target="separate">. mA x 47</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/sub-" target="separate">sub- x 68</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/. ms" target="separate">. ms x 62</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/run-" target="separate">run- x 61</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/stimulation" target="separate">stimulation x 41</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7198792" target="separate" title="remote PDF on server">PMC7198792</a>
       <a href="PMC7198792/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Perspectives on Using Online Platforms for Promoting Running and Walking Activities.">
         <i>titl: </i>Perspectives on Using Online P ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="null">
         <i>abst: </i>null
        </span>
       </div>
      </td>
      <td>
       <div title="3">
        <span>
         <a href="http://en.wikipedia.org/wiki/Hungary" target="separate">Hungary</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Brazil" target="separate">Brazil</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Thailand" target="separate">Thailand</a>
        </span>
        <br/>
       </div>
      </td>
      <td/>
      <td>
       <div title="8">
        <span>
         <a href="http://en.wikipedia.org/wiki/running" target="separate">running x 22</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/online" target="separate">online x 23</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/virtual" target="separate">virtual x 62</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/physical" target="separate">physical x 25</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/()." target="separate">(). x 25</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7200005" target="separate" title="remote PDF on server">PMC7200005</a>
       <a href="PMC7200005/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="A simple method to assess and report thematic saturation in qualitative research.">
         <i>titl: </i>A simple method to assess and ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="Data saturation is the most commonly employed concept for estimating sample sizes in qualitative research. Over the past 20 years, scholars using both empirical research and mathematical/statistical models have made significant contributions to the question: How many qualitative interviews are enough? This body of work has advanced the evidence base for sample size estimation in qualitative inquiry during the design phase of a study, prior to data collection, but it does not provide qualitative researchers with a simple and reliable way to determine the adequacy of sample sizes during and/or after data collection. Using the principle of saturation as a foundation, we describe and validate a simple-to-apply method for assessing and reporting on saturation in the context of inductive thematic analyses. Following a review of the empirical research on data saturation and sample size estimation in qualitative research, we propose an alternative way to evaluate saturation that overcomes the shortcomings and challenges associated with existing methods identified in our review. Our approach includes three primary elements in its calculation and assessment: Base Size, Run Length, and New Information Threshold. We additionally propose a more flexible approach to reporting saturation. To validate our method, we use a bootstrapping technique on three existing thematically coded qualitative datasets generated from in-depth interviews. Results from this analysis indicate the method we propose to assess and report on saturation is feasible and congruent with findings from earlier studies.">
         <i>abst: </i>Data saturation is the most co ...
        </span>
       </div>
      </td>
      <td>
       <div title="8">
        <span>
         <a href="http://en.wikipedia.org/wiki/Kenya" target="separate">Kenya</a> x 3
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States</a> x 2
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/New" target="separate">New Zealand</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/South" target="separate">South Africa</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/South" target="separate">South Africa.</a>
        </span>
       </div>
      </td>
      <td>
       <div title="3">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a> x 3
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="24">
        <span>
         <a href="http://en.wikipedia.org/wiki/unique" target="separate">unique x 22</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/method" target="separate">method x 27</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/research" target="separate">research x 25</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/saturation" target="separate">saturation x 111</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/interviews" target="separate">interviews x 93</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7200705" target="separate" title="remote PDF on server">PMC7200705</a>
       <a href="PMC7200705/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Quantifying biodiversity trade-offs in the face of widespread renewable and unconventional energy development.">
         <i>titl: </i>Quantifying biodiversity trade ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="The challenge of balancing biodiversity protection with economic growth is epitomized by the development of renewable and unconventional energy, whose adoption is aimed at stemming the impacts of global climate change, yet has outpaced our understanding of biodiversity impacts. We evaluated the potential conflict between biodiversity protection and future electricity generation from renewable (wind farms, run-of-river hydro) and non-renewable (shale gas) sources in British Columbia (BC), Canada using three metrics: greenhouse gas (GHG) emissions, electricity cost, and overlap between future development and conservation priorities for several fish and wildlife groups - small-bodied vertebrates, large mammals, freshwater fish - and undisturbed landscapes. Sharp trade-offs in global versus regional biodiversity conservation exist for all energy technologies, and in BC they are currently smallest for wind energy: low GHG emissions, low-moderate overlap with top conservation priorities, and competitive energy cost. GHG emissions from shale gas are 1000 times higher than those from renewable sources, and run-of-river hydro has high overlap with conservation priorities for small-bodied vertebrates. When all species groups were considered simultaneously, run-of-river hydro had moderate overlap (0.56), while shale gas and onshore wind had low overlap with top conservation priorities (0.23 and 0.24, respectively). The unintended cost of distributed energy sources for regional biodiversity suggest that trade-offs based on more diverse metrics must be incorporated into energy planning.">
         <i>abst: </i>The challenge of balancing bio ...
        </span>
       </div>
      </td>
      <td>
       <div title="4">
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States,</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Canada" target="separate">Canada</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States.</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States</a>
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="9">
        <span>
         <a href="http://en.wikipedia.org/wiki/greenhouse" target="separate">greenhouse</a> x 6
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/anthropogenic" target="separate">anthropogenic</a> x 2
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a>
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="27">
        <span>
         <a href="http://en.wikipedia.org/wiki/electricity" target="separate">electricity x 35</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/conservation" target="separate">conservation x 84</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/gas" target="separate">gas x 60</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/spatial" target="separate">spatial x 27</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/energy" target="separate">energy x 124</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7200977" target="separate" title="remote PDF on server">PMC7200977</a>
       <a href="PMC7200977/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="A Non-invasive Method to Diagnose Lung Adenocarcinoma.">
         <i>titl: </i>A Non-invasive Method to Diagn ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="Purpose: To find out the CT radiomics features of differentiating lung adenocarcinoma from another lung cancer histological type. Methods: This was a historical cohort study, three independent lung cancer cohorts included. One cohort was used to evaluate the stability of radiomics features, one cohort was used to feature selection, and the last was used to construct and evaluate classification models. The research is divided into four steps: region of interest segmentation, feature extraction, feature selection, and model building and validation. The feature selection methods included the intraclass correlation coefficient, ReliefF coefficient, and Partition-Membership filter. The performance metrics of the classification model included accuracy (Acc), precision (Pre), area under curve (AUC), and kappa statistics. Results: The 10 features (First order shape features: Sphericity and Compacity, Gray-Level Run Length Matrix: Short-Run Emphasis, Low Gray-level Run Emphasis, and High Gray-level Run Emphasis, Gray Level Co-occurrence Matrix: Homogeneity, Energy, Contrast, Correlation, and Dissimilarity) showed the most stable and classification capability. The 6 classifiers, Logistic regression classifier (LR), Sequence Minimum Optimization algorithm, Random Forest, KStar, Naive Bayes and Random Committee, have great performance both on the train and the test sets, and especially LR has the best performance on the test set (Acc = 98.72, Pre = 0.988, AUC = 1, and kappa = 0.974). Conclusion: Lung adenocarcinoma can be identified based on CT radiomics features. We can diagnose lung adenocarcinoma with CT non-invasively.">
         <i>abst: </i>Purpose: To find out the CT ra ...
        </span>
       </div>
      </td>
      <td>
       <div title="3">
        <span>
         <a href="http://en.wikipedia.org/wiki/New" target="separate">New Zealand</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Canada" target="separate">Canada</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States</a>
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="18">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a> x 18
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="11">
        <span>
         <a href="http://en.wikipedia.org/wiki/cancer" target="separate">cancer x 22</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Lung" target="separate">Lung x 21</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/lung" target="separate">lung x 52</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/set" target="separate">set x 37</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/Adc" target="separate">Adc x 21</a>
        </span>
       </div>
      </td>
     </tr>
     <tr>
      <td title="fixme">
       <a href="http://europepmc.org/articles/PMC7235041" target="separate" title="remote PDF on server">PMC7235041</a>
       <a href="PMC7235041/scholarly.html" target="separate" title="HTML on local server">local</a>
      </td>
      <td>
       <div>
        <span class="titl" title="Using the force: STEM knowledge and experience construct shared neural representations of engineering concepts.">
         <i>titl: </i>Using the force: STEM knowledg ...
        </span>
        <br/>
        <span class="date" title="">
         <i>date: </i>
        </span>
        <span class="jour" title="">
         <i>jour: </i>
        </span>
        <br/>
        <span class="abst" title="How does STEM knowledge learned in school change students’ brains? Using fMRI, we presented photographs of real-world structures to engineering students with classroom-based knowledge and hands-on lab experience, examining how their brain activity differentiated them from their “novice” peers not pursuing engineering degrees. A data-driven MVPA and machine-learning approach revealed that neural response patterns of engineering students were convergent with each other and distinct from novices’ when considering physical forces acting on the structures. Furthermore, informational network analysis demonstrated that the distinct neural response patterns of engineering students reflected relevant concept knowledge: learned categories of mechanical structures. Information about mechanical categories was predominantly represented in bilateral anterior ventral occipitotemporal regions. Importantly, mechanical categories were not explicitly referenced in the experiment, nor does visual similarity between stimuli account for mechanical category distinctions. The results demonstrate how learning abstract STEM concepts in the classroom influences neural representations of objects in the world.">
         <i>abst: </i>How does STEM knowledge learne ...
        </span>
       </div>
      </td>
      <td>
       <div title="1">
        <span>
         <a href="http://en.wikipedia.org/wiki/United" target="separate">United States.</a>
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="28">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model</a> x 26
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/feedback" target="separate">feedback</a> x 2
        </span>
        <br/>
       </div>
      </td>
      <td>
       <div title="32">
        <span>
         <a href="http://en.wikipedia.org/wiki/model" target="separate">model x 26</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/surface" target="separate">surface x 21</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/fMRI" target="separate">fMRI x 36</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/engineering" target="separate">engineering x 61</a>
        </span>
        <br/>
        <span>
         <a href="http://en.wikipedia.org/wiki/neural" target="separate">neural x 56</a>
        </span>
       </div>
      </td>
     </tr>
    </tbody>
    <tfoot/>
   </table>



