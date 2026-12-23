# Render Video on Colab GPU

## Prepare the notebook before you start

- Open the notebook that will run the render and read every cell before you start it.

- Confirm the notebook contains the setup cell and the render cells and the cut list or clip list the render needs.

- Paste the render script from the prepared cut package into the notebook when a render cell is missing and do not start a run from a setup only notebook.

- Keep the source files and the render script in the same Drive folder the notebook expects and confirm each file is present before you run anything.

- Prepare the cut list on the VM when preparation is allowed and keep the final render off the VM.

## Check GPU access and limits

- Change the runtime type to GPU and confirm the GPU with nvidia-smi before you render.

- Stop when Colab reports that it cannot connect to a GPU backend or that usage limits apply and wait for a later retry.

- Do not buy a paid GPU plan and do not move the render to the CPU VM when the free GPU is unavailable.

- Record the GPU model and the time of the denial so a later retry can tell whether capacity has returned.

## Mount Drive and complete verification first

- Get an explicit standby confirmation for the phone tap before you start the session, because an order to start rendering late at night is not the same as the user standing by with their phone. Ask for that confirmation first when it is missing, even when the source upload can proceed without it.

- Mount Drive at the start of the Colab session before you download sources or start a render.

- Ping once when the tap prompt is live with the exact number to tap, complete the tap, and confirm the mount is ready and the output folder is writable before you run a render cell.

- Do not leave a session waiting at the mount for hours when no tap arrives. End or abandon it, report that nothing rendered and where the source is safe, and offer a retry for a time when the user confirms standby.

- Do not start a render that will need a phone tap at the copy step when the user is asleep or unavailable.

- Stop and report the mount state instead of ending the session when the copy step asks for verification again.

## Render in small verified batches

- Render one test clip first and check its subtitles and framing before you render the rest of the batch.

- Render in batches of no more than 10 clips so a dropped session loses only a small batch.

- Split a long AV1 source into segments and join the rendered segments when a single decode runs out of memory.

- Keep the NVENC encoder for the video encode and keep the CPU filters for blur and subtitle burn in as the tested template does.

- Stop the batch when an encode fails and read the error before you retry the same clip.

## Verify the output

- Run ffprobe on each output file and confirm the resolution and the duration match the cut list.

- Confirm the output file is in the Drive output folder and that its size is consistent with its duration.

- Confirm each output file is copied to Drive and readable before you end the session.

- Log the completed clips and the failed clips separately so a retry starts only from the failed clips.

- Report the GPU model and the verified dimensions and durations when the batch finishes.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding and moving source files and rendered outputs in Drive.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google Colab](https://colab.research.google.com/) for running the GPU notebook. Carry the notebook file and the cut list into the browser task and verify the runtime type is GPU and the render cells are present before you run anything.

## Alternatives for better results

- Try Kaggle GPU when Colab has no free GPU and the user has agreed to that route.

- Upload a large source to Drive overnight and render the next day when the upload would otherwise block the render session.

- Use a smaller faster-whisper model when transcription speed matters more than transcription accuracy for a first test clip.
