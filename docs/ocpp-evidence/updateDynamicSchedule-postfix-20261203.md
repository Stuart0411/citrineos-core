# UpdateDynamicSchedule Post-Fix Evidence (2026-12-03)

## Run Metadata
- Marker UTC: `2026-12-02T22:22:42.9696028Z`
- Environment: local docker compose (`citrine`, `ems-addon`)
- Intent mode: `dryRun=false`

## Request/State Evidence
- POST `/intents` response:
  - `status: accepted`
  - `stationTargetCount: 1`
  - `derActionCount: 0`
- State transition:
  - `acceptedCount: 1 -> 2`
  - `publishedCount: 1 -> 2`

## Key Log Evidence Since Marker
- Authorization and endpoint hit:
  - `Authorized user local-admin for POST /ocpp/2.1/smartcharging/updateDynamicSchedule?tenantId=1&identifier=10919352`
- Request schema mapping active:
  - `Updated call schema id: ocpp2.1-UpdateDynamicScheduleRequest`
- Outbound frame persisted:
  - `Persisted outbound frame ... (action: UpdateDynamicSchedule)`
- Response schema mapping active:
  - `Updated call result schema id: ocpp2.1-UpdateDynamicScheduleResponse`
- Inbound frame persisted:
  - `Persisted inbound frame ... (action: UpdateDynamicSchedule)`

## Negative Assertions (Not Present In This Run)
- No `No schema found for action UpdateDynamicSchedule`
- No `No schema found for call result with action UpdateDynamicSchedule`

## Patched Source
- `packages/base/src/interfaces/schema/mapping-schema.ts`
  - Added `UpdateDynamicScheduleRequestSchema` to `OCPP2_1_CALL_SCHEMA_RECORD`
  - Added `UpdateDynamicScheduleResponseSchema` to `OCPP2_1_CALL_RESULT_SCHEMA_RECORD`
