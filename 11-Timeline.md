# Timeline

## Project Timeline

| Week | Phase | Main Tasks | Expected Outcome |
|---|---|---|---|
| Week 10 | Research and Planning | Research BLE data muling, BLE mesh flooding, Thingy:52 sensor support, NUS communication, dashboard options, and Zephyr libraries. Finalise system architecture, equipment list, node roles, and message protocol design. | Clear project scope, confirmed hardware plan, initial wiki structure, and proposed communication design. |
| Week 11 - First Half | Milestone Preparation and Presentation | Prepare milestone presentation, complete required wiki sections, finalise block diagram, software flowchart, message protocol diagrams, DIKW abstraction, KPIs, and task allocation. | Milestone presentation delivered for the proposed project. |
| Week 11 - Second Half | Initial Implementation | Start firmware development. Bring up Thingy:52 sensor readings, implement basic BLE advertising/scanning, define record format, and begin mobile node/base node NUS communication. | Basic sensor output and early BLE communication working. |
| Week 12 | Main Implementation and Integration | Implement sensor node data sampling, local buffering, command handling, ACK mechanism, mobile node data collection, mule-to-base transfer, base-to-PC serial output, dashboard parsing, and basic environmental scoring. | End-to-end data path mostly working from sensor nodes to dashboard. |
| Week 13 | Final Integration, Testing, and Demo | Debug full system, test BLE reliability, validate ACK and timeout handling, finalise dashboard, test buzzer/alert behaviour, collect demo results, prepare poster, and rehearse final demonstration. | Final demo-ready system with working sensor-to-dashboard pipeline and documented results. |

## Gantt Chart

```mermaid
gantt
    title Black-Valetudo Project Timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d

    section Week 10 Research and Planning
    Research BLE data muling and mesh flooding       :a1, 2026-05-11, 2d
    Research Thingy52 sensors and Zephyr support     :a2, 2026-05-12, 2d
    Finalise architecture and equipment list         :a3, 2026-05-13, 2d
    Draft wiki structure and project proposal        :a4, 2026-05-14, 2d

    section Week 11 Milestone
    Complete milestone wiki sections                 :b1, 2026-05-18, 2d
    Prepare milestone presentation                   :b2, 2026-05-19, 2d
    Milestone presentation                           :milestone, b3, 2026-05-21, 1d

    section Week 11 Second Half Implementation
    Bring up sensor readings                         :c1, 2026-05-22, 2d
    Implement initial BLE advertising and scanning   :c2, 2026-05-22, 2d
    Define message and record format                 :c3, 2026-05-23, 1d

    section Week 12 Main Implementation
    Implement sensor node buffering                  :d1, 2026-05-25, 2d
    Implement mobile node collection logic           :d2, 2026-05-26, 3d
    Implement mule to base NUS upload                :d3, 2026-05-27, 3d
    Implement base to PC serial forwarding           :d4, 2026-05-28, 2d
    Build dashboard and data parsing                 :d5, 2026-05-28, 3d
    Add environmental scoring and alert logic        :d6, 2026-05-30, 2d

    section Week 13 Final Demo
    Full system integration testing                  :e1, 2026-06-01, 2d
    Debug BLE reliability and ACK handling           :e2, 2026-06-02, 2d
    Finalise dashboard and buzzer alert              :e3, 2026-06-03, 2d
    Prepare poster and final documentation           :e4, 2026-06-04, 2d
    Final demo rehearsal                             :e5, 2026-06-05, 1d
    Final demo                                       :milestone, e6, 2026-06-06, 1d
```