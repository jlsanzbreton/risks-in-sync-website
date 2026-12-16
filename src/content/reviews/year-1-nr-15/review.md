---
schema_version: 2
id: crr-y1-n15
slug: year-1-nr-15
status: ready_for_pr
issue:
  year: 1
  number: 15
  label: Year 1 · Nr. 15
review_period:
  start: 2026-12-08
  end: 2026-12-14
publication_date: 2026-12-15
title: A blackout reaches the tap
dek: In Asunción, storm damage to the electricity network disrupted water pumping and tightened the margin for hospital continuity. The important question is not whether one system failed, but how dependencies were managed together.
summary: A December storm in Paraguay showed how damage to power distribution can reach water supply and hospital continuity—and where restoration priorities became a system-level buffer.
author: Jose Luis Sanz
language: en
method_version: risks-in-sync-v1
editorial: The paths that a disruption wave can follow could be convoluted and multiple, rather than clear and direct. In complex socio-technical systems this might be the rule, not the exception. Preparedness therefore, must also include a path agnostic buffer that allows a given system to respond, even in unexpected circumstances.
cascade:
  title: From storm damage to essential services
  subtitle: A documented dependency chain across power, water and health care
  steps:
    - Storm damages distribution
    - Power supply fails
    - Water pumping degrades
    - Care shifts to generators
    - Fuel and access tighten
    - Essential services prioritized
    - Power returns gradually
  outcome_status: partially_propagated
  observed_outcome: Storm damage caused widespread power loss around Asunción, compromised water pumping and placed health facilities on emergency power, while coordinated restoration progressively recovered essential services.
  counterfactual_outcome: null
  evidence_status: REPORTED
  note: The spine records documented dependency crossings, not every consequence of the storm. Hospital generator risk is reported; a system-wide loss of critical care is not established.
sources:
  - id: decree-7320
    title: "Decree No. 7320: Emergency declaration following the 8–9 December storm"
    publisher: Presidency of the Republic of Paraguay / Ministry of the Interior
    url: https://decretos.presidencia.gov.py/api/norma/download/6b197f882b349e64bdeffa71
    published_date: 2026-12-09
    accessed_date: 2026-12-16
    kind: primary
    verification: verified
    note: Records the storm, distribution-network damage, disruption to water pumping, hospital generator reliance, access constraints and the 30-day emergency declaration.
  - id: ande-update
    title: Comunicado de Prensa No. 6 – Actualización
    publisher: Administración Nacional de Electricidad (ANDE)
    url: https://www.ande.gov.py/interna.php?id=15869
    published_date: 2026-12-10
    accessed_date: 2026-12-16
    kind: primary
    verification: verified
    note: Reports restoration progress, scale of affected customers and prioritisation of hospitals, water supply systems and public security sites.
  - id: ips-update
    title: IPS reporta afectaciones por la tormenta del 8 de diciembre y mantiene operativos sus servicios de salud a nivel país
    publisher: Instituto de Previsión Social
    url: https://portal.ips.gov.py/sistemas/ipsportal/noticia.php?cod=5047
    published_date: 2026-12-09
    accessed_date: 2026-12-16
    kind: primary
    verification: verified
    note: Documents storm impacts and access obstructions at Hospital Central while stating that the health network maintained operations.
  - id: presidency-response
    title: El Poder Ejecutivo declara emergencia por 30 días en Asunción y seis departamentos para acelerar la asistencia del Estado
    publisher: Presidency of the Republic of Paraguay
    url: https://www.presidencia.gov.py/noticias/el-poder-ejecutivo-declara-emergencia-por-30-dias-en-asuncion-y-seis-departamentos-para-acelerar-la-asistencia-del-estado/
    published_date: 2026-12-09
    accessed_date: 2026-12-16
    kind: primary
    verification: verified
    note: Describes coordinated restoration and priority work on hospitals, treatment plants and main electricity feeders.
  - id: ap-storm
    title: Storms tear through Paraguay’s capital, killing at least 11 and cutting power to most of the city
    publisher: Associated Press
    url: https://apnews.com/article/paraguay-asuncion-storms-el-nino-extreme-weather-power-outage-alliana-a8c49ac0373811f0172a8c92c8662159
    published_date: 2026-12-09
    accessed_date: 2026-12-16
    kind: secondary
    verification: verified
    note: Independently reports storm impacts, widespread outages, blocked roads and disruption to drinking-water supply.
images: []
assets:
  cover:
    id: n15-cover
    path: assets/cover.png
    alt: A red dot marks the tiny tip of an iceberg above the waterline. Most of the iceberg lies below it.
    decorative: false
    credit: Provided by Jose Luis Sanz
    source_url: https://risksinsync.com
    rights_basis: Provided by Jose Luis Sanz for publication in Cascade Risk Review.
    verification: cleared
  homepage_vignette:
    id: n15-homepage-vignette
    path: assets/homepage-vignette.jpg
    alt: As a herd of wildebeest prepares to cross, a cutaway reveals two crocodiles beneath the glare and lotus leaves. The older leader says, ‘Not now. The glare hides what’s underneath.’ The lieutenant replies, ‘He’s getting old. Across, everyone!’
    decorative: false
    label: Limits of observability
    caption: The old leader doesn’t know what’s under the water. He knows he can’t see it.
    credit: Provided by Jose Luis Sanz
    source_url: https://risksinsync.com
    rights_basis: Provided by Jose Luis Sanz for publication in Cascade Risk Review.
    verification: cleared
editorial_modules:
  - type: operator_checklist
    items:
      - signal: Power loss affects pumping stations or water treatment
        response: Treat water continuity as an immediate electricity-restoration priority, not as a later public-utility issue.
      - signal: Hospitals switch to emergency generation
        response: Confirm fuel endurance, access routes and replenishment responsibility before generator reserves become the limiting buffer.
      - signal: Fallen trees block repair and ambulance routes
        response: Coordinate clearing, electrical isolation and essential-service access as one operational queue.
---

The storm that hit Asunción on the night of 8 December was not only a weather emergency. It was a test of dependencies that normally remain out of view: electricity runs pumps; pumps support water supply; hospitals need both, and their fallback generators need fuel, access and people able to reach them. A single violent event damaged many assets at once, but the most consequential crossings came afterward, when power loss moved into other essential services.

This is not a story of inevitable collapse. Paraguay’s response restored electricity in stages, gave priority to hospitals and water infrastructure, and kept health services operating. It is a story about a narrower margin: how quickly a direct physical shock can turn into a service-continuity problem when several systems rely on the same damaged network and the same constrained recovery capacity.

## The event

During the night of 8–9 December, a severe storm brought high winds and heavy rain to Asunción, the metropolitan area and other parts of Paraguay. The subsequent emergency decree records winds of 100–120 kilometres per hour, fatalities and injuries from falling trees and structural damage, and widespread effects on roads and infrastructure. [Decree No. 7320](https://decretos.presidencia.gov.py/api/norma/download/6b197f882b349e64bdeffa71) declared a 30-day emergency across Asunción and several departments.

The immediate damage was distributed rather than sequential: trees, poles and cables fell; streets and access routes were blocked; buildings were damaged; the power distribution network lost multiple medium-voltage lines. [Associated Press](https://apnews.com/article/paraguay-asuncion-storms-el-nino-extreme-weather-power-outage-alliana-a8c49ac0373811f0172a8c92c8662159) reported that most of greater Asunción was without power on the following morning and that the outage also interrupted drinking-water supply for large numbers of people.

That distinction matters. A storm can damage power, roads, homes and hospitals in parallel without forming a single domino chain. Here, however, the official record identifies a direct dependency crossing: electricity disruption compromised ESSAP’s pumping and water provision. It also identifies a second: health facilities had to sustain critical services with generators, making fuel availability and physical access operationally relevant.

## The cascade

<!-- CASCADE_DIAGRAM -->

The honest spine is therefore short. The weather event damaged the distribution system; electricity loss affected pumping and water provision; hospitals shifted part of their safety margin to emergency generation. Fallen trees and damaged roads complicated movement by ambulances, fire crews and repair teams. The final stages were not passive recovery: restoration priorities determined which services regained margin first.

This is best understood as **partial propagation inside a wider common-cause event**. The storm did not simply travel from a pole to a pipe to a hospital. It physically affected many assets at once. Yet electricity was also a coupling point: its loss changed the operating state of water supply and made hospital continuity more dependent on generator fuel and access. Calling everything a cascade would erase that difference; calling it only storm damage would miss the dependency.

The scale of the electrical disruption made prioritisation consequential. ANDE reported that more than 80% of customers in Asunción and the metropolitan area had been affected, and said it had identified 42 essential-service locations, including hospitals, health centres, water-supply systems and public-security institutions. By 10 December, it reported 33 of those locations restored. [ANDE’s update](https://www.ande.gov.py/interna.php?id=15869) describes that restoration sequence, not merely a return of aggregate service.

## What worked

The first protection was not a single physical barrier. It was the ability to re-order recovery. ANDE prioritised hospitals and water systems rather than treating all customer restoration as equivalent. The Presidency reported teams working on hospitals, treatment plants and main feeders, while water supply was progressively restored as electricity returned to the Viñas Cué plant. [The official response update](https://www.presidencia.gov.py/noticias/el-poder-ejecutivo-declara-emergencia-por-30-dias-en-asuncion-y-seis-departamentos-para-acelerar-la-asistencia-del-estado/) shows a practical recognition that restoring power to a pump can protect many users at once.

Hospital continuity was also not left entirely to the main grid. The emergency decree records generator use for critical functions, and ANDE noted that named hospitals had emergency generators. The Instituto de Previsión Social reported that its health services remained operational nationally, even though its Hospital Central had blocked access, fallen trees and material damage. [IPS’s account](https://portal.ips.gov.py/sistemas/ipsportal/noticia.php?cod=5047) is an important boundary on the story: emergency operations were stressed, but not demonstrated to have failed system-wide.

Finally, the declaration of emergency made coordination a formal task across state bodies. That does not prove perfect execution. It does show that the response recognized the event as exceeding routine, siloed restoration.

## What didn't — or we don't know

The same facts reveal narrow buffers. Generators can protect critical care from an outage, but they exchange one dependency for several others: fuel stocks, delivery routes, maintenance, staffing and clear responsibility for replenishment. The decree identifies the risk of fuel exhaustion for intensive-care continuity; it does not establish that this occurred. That distinction should remain firm.

Nor does a percentage of electrical restoration tell us whether the highest-consequence dependencies were secure. A power-network recovery can look substantial while a water station, a hospital feeder or a blocked route remains vulnerable. ANDE’s prioritised list makes this visible, but public reporting does not yet provide a complete timeline for every water facility, generator fuel reserve or hospital service.

The storm also arrived while the Paraguay River was at a red-alert level in Asunción. That coincidence increased the response burden, but the available record does not demonstrate that river flooding caused the electricity-to-water-to-health sequence. It is a contextual pressure, not a proven link in the spine.

## Gray Zones

**Uncertainty is material.** Public information establishes the dependency crossings, but not the duration and local severity of every interruption. The exact extent of hospital reliance on generators, the fuel endurance at each site and the sequence of water restoration remain incomplete.

**Ownership is material.** The chain crosses electricity distribution, water provision, hospitals, emergency management, road clearance and fuel logistics. Each organisation may manage its own asset well while the joint margin—access to fuel while roads are blocked, for example—remains thin.

**Constraints are material.** Repair crews, access routes, generators and fuel are all finite. The constraint was not simply damaged equipment; it was the simultaneous demand for recovery across several essential services.

**Over-reliance is evidenced only cautiously.** It would be too strong to claim that Paraguay relied on one point of failure. But the event does show the practical importance of electrical supply as a shared enabling condition for water and health services.

## Risks In Sync

The conventional explanation is already powerful: a severe storm damaged infrastructure, and emergency responders restored it. Risks In Sync adds value only if it makes the dependency crossings and recovery choices clearer. Here it does: the analytical unit is not “the blackout,” but the changing margin between a disrupted grid, water pumping, hospital generators, fuel logistics and route access.

The rival explanation is a common-cause account in which the storm independently damaged everything that mattered. That is partly true. The method must retain it. The reason to keep a cascade spine is the official evidence that loss of electricity compromised pumping and shifted hospitals to backup power. Evidence that water pumping continued normally despite the outage, or that hospitals never depended on generators, would weaken the propagation claim. It would not weaken the account of widespread storm damage.

## What this case changes

The practical lesson is modest: recovery plans should test dependency packages, not only asset failures. A power exercise that excludes water pumping, hospital fuel endurance and route clearance can overstate resilience because each subsystem may appear prepared in isolation.

This does not require predicting a catastrophe. It requires asking, before the next storm, which essential services are electrically dependent, how long their alternatives last, who owns replenishment, and what happens if the road to the backup is blocked at the same time. The useful threshold is not a dramatic failure; it is the point at which restoration priorities can no longer keep service continuity ahead of accumulating demand.

## Evidence status

### REPORTED

Official Paraguayan sources report storm damage to distribution infrastructure, compromised water pumping, generator reliance at health facilities, blocked routes and staged priority restoration. AP independently reports widespread outages and water-supply disruption.

### OBSERVED

The reviewed record establishes that a severe storm occurred on 8–9 December and that electricity, water provision, road access and health-service operations were affected. It also establishes a declared emergency and a prioritised restoration effort.

### INFERRED

The case suggests that the main systemic risk lay in shared recovery constraints—repair capacity, access and fuel—rather than in any single broken asset. That is an interpretation of the documented dependencies, not a measured model of failure probability.

### UNKNOWN

Public sources do not yet establish a complete chronology for water restoration, generator fuel use or every clinical consequence. They do not show a system-wide loss of critical care, nor do they prove that the river rise propagated through the same chain.

<!-- PRIVATE_FEEDBACK -->

## SOURCES
