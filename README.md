# Yongjin Kim Portfolio

Personal engineering portfolio published at [kywls405.github.io](https://kywls405.github.io/).

The site highlights work in:

- Rocket avionics and hardware-in-the-loop testing
- IMU-based active suspension with STM32 chassis PD control and Arduino Wi-Fi telemetry
- FPGA-accelerated multi-sensor navigation with published integration sources and research poster
- INS/GNSS navigation and sensor fusion
- Vision and optical navigation prototypes
- Optical-flow finger pointing and connected object-edge selection
- Ground-control and telemetry software
- RISC-V CNN kernel optimization
- RTL neural-network acceleration
- Zynq FFT software optimization
- Pipelined CPU architecture
- Embedded vision prototypes
- Hankkojip smart spice dispensing with web and Flutter interfaces

## Active suspension release

The active-suspension card links to the [final source and implementation guide](https://github.com/kywls405/stroller-active-suspension), [demonstration video](https://github.com/kywls405/stroller-active-suspension/blob/main/Display_Video.mp4), and [submission report (PDF)](https://github.com/kywls405/stroller-active-suspension/blob/main/IMU%20%EA%B8%B0%EB%B0%98%20%EC%95%A1%ED%8B%B0%EB%B8%8C%20%EC%84%9C%EC%8A%A4%ED%8E%9C%EC%85%98%20%EC%9C%A0%EB%AA%A8%EC%B0%A8%EC%9D%98%20%EC%A7%84%EB%8F%99%20%EC%A0%80%EA%B0%90%20%EB%B0%8F%20%EC%9E%90%EC%84%B8%20%EC%95%88%EC%A0%95%ED%99%94%20%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf). The card summarizes the implemented firmware, telemetry, and completed project performance evaluation.

## Repository and recognition update

The site links to the account's 13 public project repositories and available research posters, demonstration videos, and reports. Project descriptions follow the implementation and validation scope documented in each repository.

The FPGA card now links to the published integration source and research poster. The HILS, Tello, and WineQueen descriptions follow their current public repositories, including the distinction between demonstrated person detection and unfinished person-following control. The former landing-target and UWB/IMU plans were replaced by the finger-pointing and Hankkojip course projects.

Awards retain the site's date/title/competition/team card format. The 2026 records use the supplied award reference: Grand Prize (1st Place), Perigee Aerospace, November; Sponsor Award (2nd Place), Korean Air, November; and Excellence Award (3rd Place), Korea Foundation for Science and Creativity (KOSAC), September. The 2025 award remains unchanged.

## Conference presentations

The Experience section includes a separate Conference Presentations entry for the November 2026 KSAS Fall Conference poster, using the presentation title in the current CV. The supplied conference photograph opens at full size, while the FPGA project card retains its architecture image. The public photo copy excludes location and camera metadata without changing the decoded image. The original photo, CV, and poster PDF are unchanged.

## Local preview

Open `index.html` directly, or run a static server from the repository root:

```bash
python -m http.server 4173
```

## Structure

```text
.
|-- assets/       Optimized public images used by the site
|-- index.html    Page structure and project content
|-- portfolio-v6.css  Responsive visual system
`-- portfolio-v2.js   Navigation and active-section behavior
```

The portfolio is deployed through GitHub Pages from the `main` branch.

## Project images

Each project card links to a larger image. Image captions are omitted from the cards; descriptive alternative text remains available. The grid uses prototype photographs, recorded demonstrations, original report figures, and clearly labelled architecture drawings. The RISC-V project now has a full card. Photographs use optimized WebP files, while the CPU diagram uses SVG; images retain descriptive alternative text and lazy loading.

| Project | Image source |
| --- | --- |
| Rocket avionics / GCS | Original rocket-avionics-card.png photograph, retained unchanged |
| Active suspension | Device photograph in the published demonstration video, approximately 1:50 |
| FPGA navigation | Research poster, Figure 1, FPGA–MCU architecture |
| INS/GNSS | Montage of original 2D and 3D trajectories, position errors, and the navigation module shown in INCL study material |
| Finger pointing | Original webcam demonstration from the final presentation |
| Tiny neural network accelerator | Implementation overview redrawn from the submitted RTL and final report; original module drawing retained in the project README |
| Zynq FFT | Project-specific ARM software FFT overview with the actual Zybo board photograph from the supplied lab material |
| Tiny CPU | Connected functional overview with separate main-datapath, branch/write-back, and representative forwarding views |
| DJI Tello | Published photograph of the flight and person-detection experiment |
| WineQueen | Published prototype photograph, overview and touchscreen detail |
| Hankkojip | Final report, page 12, assembled dispenser photograph |
| RISC-V CNN optimization | Project-specific dataflow overview for the four optimized kernels; the original memory-path diagram and performance chart are retained in the project README |

Visual presentation was informed by Prof. Seunghyun Moon's [ISA Lab. research](http://isa.konkuk.ac.kr/src/research.html) and [courses](http://isa.konkuk.ac.kr/src/course.html), Prof. Chester Sungchung Park's [SoC Design Lab.](https://sites.google.com/site/kusocdesignlab/soc-design-lab) and [lecture index](https://sites.google.com/site/kusocdesignlab/lecture-notes), and the supplied local reports. Diagrams describe these project implementations; supporting original figures and numeric results remain in the project READMEs.
