# Timeline

## Project Timeline

| Week | Phase | Main Tasks | Expected Outcome |
|---|---|---|---|
| Week 10 | Research and Planning | Research BLE data muling, BLE mesh flooding, Thingy:52 sensor support, NUS communication, dashboard options, and Zephyr libraries. Finalise system architecture, equipment list, node roles, and message protocol design. | Clear project scope, confirmed hardware plan, initial wiki structure, and proposed communication design. |
| Week 10 | Milestone Preparation and Presentation | Complete required wiki sections, finalise block diagram, software flowchart, message protocol diagrams, DIKW abstraction, KPIs, and task allocation. Present the proposed project on 13 May 2026. | Milestone presentation delivered for the proposed project. |
| Week 11 | Initial Implementation | Start firmware development. Bring up Thingy:52 sensor readings, implement basic BLE advertising/scanning, define record format, and begin mobile node/base node NUS communication. | Basic sensor output and early BLE communication working. |
| Week 12 | Main Implementation and Integration | Implement sensor node data sampling, command handling, ACK mechanism, mobile node data collection, mule-to-base transfer, base-to-PC serial output, dashboard parsing, and basic environmental scoring. | Complete sensor-to-dashboard pipeline mostly working before final demo. |
| Week 13 | Final Integration, Testing, and Demo | Debug full system, test BLE reliability, validate ACK and timeout handling, finalise dashboard, test buzzer/alert behaviour, collect demo results, prepare poster, and present final demo on 27 May 2026. | Final demo-ready system with working sensor-to-dashboard pipeline and documented results. |

## Gantt Chart

```mermaid
gantt
    title Black-Valetudo Project Timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d

    section Week 10 Research and Milestone
    Research BLE data muling and mesh flooding       :a1, 2026-05-11, 1d
    Research Thingy52 sensors and Zephyr support     :a2, 2026-05-11, 1d
    Finalise architecture and equipment list         :a3, 2026-05-12, 1d
    Complete wiki structure and project proposal     :a4, 2026-05-12, 1d
    Prepare milestone presentation                   :a5, 2026-05-12, 1d
    Milestone presentation                           :milestone, a6, 2026-05-13, 1d

    section Week 11 Initial Implementation
    Bring up Thingy52 sensor readings                :b1, 2026-05-14, 2d
    Implement initial BLE advertising and scanning   :b2, 2026-05-14, 2d
    Define message and record format                 :b3, 2026-05-15, 1d
    Begin mobile node to base NUS communication      :b4, 2026-05-15, 2d

    section Week 12 Main Implementation
    Implement sensor node sampling and command logic :c1, 2026-05-18, 2d
    Implement ACK and timeout handling               :c2, 2026-05-19, 2d
    Implement mobile node data collection            :c3, 2026-05-20, 2d
    Implement mule to base NUS upload                :c4, 2026-05-21, 2d
    Implement base to PC serial forwarding           :c5, 2026-05-22, 1d
    Build dashboard and data parsing                 :c6, 2026-05-22, 2d

    section Week 13 Final Integration and Demo
    Add environmental scoring and alert logic        :d1, 2026-05-25, 1d
    Full system integration testing                  :d2, 2026-05-25, 2d
    Debug BLE reliability and ACK handling           :d3, 2026-05-26, 1d
    Finalise dashboard and buzzer alert              :d4, 2026-05-26, 1d
    Prepare poster and final documentation           :d5, 2026-05-26, 1d
    Final demo                                       :milestone, d6, 2026-05-27, 1d
```