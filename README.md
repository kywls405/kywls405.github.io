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

The active-suspension card links to the [final source and implementation guide](https://github.com/kywls405/stroller-active-suspension), [demonstration video](https://github.com/kywls405/stroller-active-suspension/blob/main/Display_Video.mp4), and [submission report (PDF)](https://github.com/kywls405/stroller-active-suspension/blob/main/IMU%20%EA%B8%B0%EB%B0%98%20%EC%95%A1%ED%8B%B0%EB%B8%8C%20%EC%84%9C%EC%8A%A4%ED%8E%9C%EC%85%98%20%EC%9C%A0%EB%AA%A8%EC%B0%A8%EC%9D%98%20%EC%A7%84%EB%8F%99%20%EC%A0%80%EA%B0%90%20%EB%B0%8F%20%EC%9E%90%EC%84%B8%20%EC%95%88%EC%A0%95%ED%99%94%20%EC%8B%9C%EC%8A%A4%ED%85%9C.pdf). The card distinguishes implemented firmware and telemetry from ongoing closed-loop performance validation; it does not claim a measured vibration-reduction result or occupied-use safety approval.

## Repository and recognition update

The site links to the account's 13 public project repositories and available research posters, demonstration videos, and reports. Project descriptions follow the implementation and validation scope documented in each repository.

The FPGA card now links to the published integration source and research poster. The HILS, Tello, and WineQueen descriptions follow their current public repositories, including the distinction between demonstrated person detection and unfinished person-following control. Existing landing-target and UWB/IMU entries retain their ongoing status.

Awards retain the site's date/title/competition/team card format. The 2026 records use the supplied award reference: Grand Prize (1st Place), Perigee Aerospace, November; Sponsor Award (2nd Place), Korean Air, November; and Excellence Award (3rd Place), Korea Foundation for Science and Creativity (KOSAC), September. The 2025 award remains unchanged.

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
