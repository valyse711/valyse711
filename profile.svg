<svg fill="none" viewBox="0 0 800 310" width="800" height="310" xmlns="http://www.w3.org/2000/svg">
  <foreignObject width="100%" height="100%">
    <div xmlns="http://www.w3.org/1999/xhtml">
      <style>
        * {
          box-sizing: border-box;
          margin: 0;
          padding: 0;
        }

        .window {
          width: 800px;
          height: 310px;
          border-radius: 14px;
          overflow: hidden;
          position: relative;
          display: flex;
          flex-direction: column;
          background-color: #090c11;
          background-image:
            radial-gradient(circle at 86% 14%, rgba(224, 175, 104, 0.16), transparent 44%),
            radial-gradient(circle at 14% 92%, rgba(92, 156, 230, 0.10), transparent 42%),
            radial-gradient(rgba(255, 255, 255, 0.045) 1px, transparent 1px);
          background-size: 100% 100%, 100% 100%, 18px 18px;
          border: 1px solid rgba(255, 255, 255, 0.09);
          font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
          color: #e6edf3;
        }

        .topbar {
          height: 38px;
          flex-shrink: 0;
          padding: 0 16px;
          display: flex;
          align-items: center;
          justify-content: space-between;
          background: rgba(13, 17, 23, 0.85);
          border-bottom: 1px solid rgba(255, 255, 255, 0.07);
        }

        .dots {
          display: flex;
          align-items: center;
          gap: 7px;
          width: 90px;
        }

        .dot {
          width: 10px;
          height: 10px;
          border-radius: 50%;
        }

        .dot-r { background: #ff5f56; }
        .dot-y { background: #ffbd2e; }
        .dot-g { background: #27c93f; }

        .urlbar {
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 11px;
          color: #8b949e;
          background: rgba(255, 255, 255, 0.04);
          border: 1px solid rgba(255, 255, 255, 0.07);
          padding: 4px 28px;
          border-radius: 6px;
          letter-spacing: 0.4px;
        }

        .urlbar span {
          color: #e0af68;
        }

        .status {
          display: flex;
          align-items: center;
          justify-content: flex-end;
          gap: 6px;
          width: 90px;
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 10.5px;
          color: #7ee787;
        }

        .pulse {
          width: 7px;
          height: 7px;
          border-radius: 50%;
          background: #3fb950;
          animation: pulse 2.2s ease-in-out infinite;
        }

        .content {
          flex: 1;
          padding: 24px 28px;
          display: flex;
          align-items: center;
          justify-content: space-between;
          gap: 24px;
        }

        .hero {
          width: 430px;
          display: flex;
          flex-direction: column;
        }

        .eyebrow {
          display: inline-flex;
          align-items: center;
          gap: 8px;
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 11px;
          color: #e0af68;
          letter-spacing: 0.9px;
          text-transform: uppercase;
          margin-bottom: 10px;
        }

        .lt-flag {
          display: inline-flex;
          flex-direction: column;
          width: 15px;
          height: 10px;
          border-radius: 2px;
          overflow: hidden;
        }

        .lt-y { flex: 1; background: #fdb913; }
        .lt-g { flex: 1; background: #006a44; }
        .lt-r { flex: 1; background: #c1272d; }

        .title {
          font-size: 40px;
          font-weight: 800;
          letter-spacing: -1px;
          line-height: 1.05;
          color: #ffffff;
          margin-bottom: 10px;
        }

        .accent {
          color: #e0af68;
        }

        .cursor {
          display: inline-block;
          width: 11px;
          height: 30px;
          background: #e0af68;
          margin-left: 4px;
          vertical-align: -3px;
          border-radius: 2px;
          animation: blink 1.1s step-end infinite;
        }

        .bio {
          font-size: 13.5px;
          line-height: 1.55;
          color: #9aa4b2;
          margin-bottom: 20px;
        }

        .bio strong {
          color: #e6edf3;
          font-weight: 600;
        }

        .stack-title {
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 10px;
          color: #6e7681;
          text-transform: uppercase;
          letter-spacing: 1px;
          margin-bottom: 8px;
        }

        .pills {
          display: flex;
          align-items: center;
          gap: 7px;
        }

        .pill {
          display: inline-flex;
          align-items: center;
          gap: 6px;
          padding: 5px 10px;
          border-radius: 7px;
          background: rgba(255, 255, 255, 0.04);
          border: 1px solid rgba(255, 255, 255, 0.08);
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 11.5px;
          color: #dbe3ec;
        }

        .pdot {
          width: 7px;
          height: 7px;
          border-radius: 50%;
        }

        .py { background: #3776ab; }
        .rs { background: #dea584; }
        .asm { background: #e0af68; }
        .cpp { background: #5c9ce6; }
        .cu { background: #76b900; }

        .card {
          width: 288px;
          border-radius: 11px;
          background: rgba(16, 21, 29, 0.88);
          border: 1px solid rgba(224, 175, 104, 0.22);
          overflow: hidden;
        }

        .card-head {
          padding: 8px 14px;
          background: rgba(224, 175, 104, 0.06);
          border-bottom: 1px solid rgba(255, 255, 255, 0.06);
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 11px;
          color: #e0af68;
          display: flex;
          justify-content: space-between;
        }

        .card-head span {
          color: #6e7681;
        }

        .card-body {
          padding: 12px 14px;
          font-family: "SF Mono", "Fira Code", ui-monospace, Menlo, Consolas, monospace;
          font-size: 11.5px;
          line-height: 2;
        }

        .row {
          display: flex;
          justify-content: space-between;
          gap: 10px;
        }

        .k {
          color: #6e7681;
        }

        .v {
          color: #e6edf3;
          text-align: right;
        }

        .v-gold {
          color: #e0af68;
        }

        @keyframes blink {
          0%, 100% { opacity: 1; }
          50% { opacity: 0; }
        }

        @keyframes pulse {
          0%, 100% { opacity: 1; transform: scale(1); }
          50% { opacity: 0.45; transform: scale(0.85); }
        }
      </style>

      <div class="window">
        <div class="topbar">
          <div class="dots">
            <span class="dot dot-r"></span>
            <span class="dot dot-y"></span>
            <span class="dot dot-g"></span>
          </div>
          <div class="urlbar">https://<span>batman</span>.dev</div>
          <div class="status">
            <span class="pulse"></span>
            <span>online</span>
          </div>
        </div>

        <div class="content">
          <div class="hero">
            <div class="eyebrow">
              <span class="lt-flag">
                <span class="lt-y"></span>
                <span class="lt-g"></span>
                <span class="lt-r"></span>
              </span>
              <span>lithuania // 9th grade</span>
            </div>

            <div class="title">batman<span class="accent">.</span><span class="cursor"></span></div>

            <p class="bio">
              15-year-old freshman into <strong>programming</strong> &amp; <strong>reverse engineering</strong> — digging through binaries, low-level code, and GPU compute.
            </p>

            <div class="stack-title">// stack</div>
            <div class="pills">
              <span class="pill"><span class="pdot py"></span>Python</span>
              <span class="pill"><span class="pdot rs"></span>Rust</span>
              <span class="pill"><span class="pdot asm"></span>Assembly</span>
              <span class="pill"><span class="pdot cpp"></span>C++</span>
              <span class="pill"><span class="pdot cu"></span>CUDA</span>
            </div>
          </div>

          <div class="card">
            <div class="card-head">
              <div>$ whoami</div>
              <span>0x0F</span>
            </div>
            <div class="card-body">
              <div class="row"><span class="k">name</span><span class="v v-gold">batman</span></div>
              <div class="row"><span class="k">age</span><span class="v">15</span></div>
              <div class="row"><span class="k">grade</span><span class="v">9th (freshman)</span></div>
              <div class="row"><span class="k">from</span><span class="v">Lithuania</span></div>
              <div class="row"><span class="k">focus</span><span class="v">dev &amp; rev-eng</span></div>
              <div class="row"><span class="k">langs</span><span class="v v-gold">py·rs·asm·cpp·cu</span></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </foreignObject>
</svg>
