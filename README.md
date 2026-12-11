# Telehealth patient check, ID reader .NET version

Confirms the patient before a video visit starts. This is the ID reader .NET version, written in C#.

Patient takes a selfie in the waiting room. The clinician sees pass or fail, not the image.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Quick start

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

Fixes and questions are welcome. Open an issue if something breaks.
