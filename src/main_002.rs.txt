/*
--------------------------------------------------------------------------------
  Text dice for rust
--------------------------------------------------------------------------------
 */
//------------------------------------------------------------------------------
//use once_cell::sync::Lazy;
//use std::sync::Mutex;
use crossterm::event::{read, Event, KeyCode, KeyEventKind};
use std::io::{self, Write};
use rand::Rng;

const STR_HELLO: &str = "Text Dice Throw  ver 1.0.0-002.";

//------------------------------------------------------------------------------
const MAX_TILE: u8 = 9;
const MAX_SEL_OK: usize = 6;
const INI_LUCKY:i32 = 2;
const MAX_LUCKY:i32 = 5;
const INI_BEST:i32 = 100;

//--------------------------------------
#[derive(Debug, PartialEq, Eq)]
enum State {
    Busy,
    Pass,
    Over,
    Continue,
    Clear,
    Halt,
}

//--------------------------------------
#[derive(Debug, PartialEq, Eq)]
enum Phase {
    Ini,
    Wai,
    Throw,
    Judge,
    Select,
    Clear,
    Crush,
    Over,
    Halt,
}

//--------------------------------------
#[derive(Debug)]
struct Dice {
    roll: (u8, u8),
    sum: u8,
}

impl Dice {
    fn new() -> Self {
        Dice { roll: (0, 0), sum: 0 }
    }

    fn roll(&mut self) {
        let mut rng = rand::thread_rng();
        self.roll = (rng.gen_range(1..=6), rng.gen_range(1..=6));
        self.sum = self.roll.0 + self.roll.1;
    }

    fn clear(&mut self) {
        self.roll = (0, 0);
        self.sum = 0;
    }

    fn print(&self) {
        println!("\n    [{}]    [{}]", self.roll.0, self.roll.1);
    }
}

//--------------------------------------
#[derive(Debug)]
struct Tile {
    number: u8,
    marked: bool,
    enable: bool,
}

impl Tile {
    fn new(number: u8) -> Self {
        Self { number, marked: false, enable: false }
    }

    fn set_mark(&mut self) -> bool {
        if self.marked {
            false // すでにマーク済みなら失敗
        } else {
            self.marked = true;
            true
        }
    }

    fn chk_mark(&mut self) -> bool {
        self.marked
    }

    fn clear(&mut self) {
        self.marked = false;
    }

    fn set_flg(&mut self, _flg:bool) {
        self.enable = _flg;
    }
}


//--------------------------------------
struct TileBoard {
    tiles: Vec<Tile>,
}

impl TileBoard {
    fn new() -> Self {
        let tiles = (1..=MAX_TILE).map(Tile::new).collect();
        Self { tiles }
    }

    fn reset(&mut self) {
        for tile in &mut self.tiles {
            tile.clear();
        }
    }

    fn setmark(&mut self, number: u8) {
        if let Some(tile) = self.tiles.iter_mut().find(|t| t.number == number) {
            tile.set_mark();
        }
    }

    fn ismark(&mut self, number: u8) -> bool {
        if let Some(tile) = self.tiles.iter_mut().find(|t| t.number == number) {
            tile.chk_mark()
        } else {
            false
        }
    }

    fn check_all_marked(&self) -> bool {
        self.tiles.iter().all(|t| t.marked)
    }

    fn set_disable_all(&mut self) {
        for tile in &mut self.tiles {
            tile.set_flg(false);
        }
    }

    fn set_enable(&mut self, number: u8) {
        if let Some(tile) = self.tiles.iter_mut().find(|t| t.number == number) {
            tile.set_flg(true);
        }
    }

    fn isenable(&mut self, number: u8) -> bool {
        if let Some(tile) = self.tiles.iter_mut().find(|t| t.number == number) {
            tile.enable
        } else {
            false
        }
    }

    fn print(&self) {
        for tile in &self.tiles {
            print!("  ");
            if tile.marked {
              print!("-");
            } else {
              print!("{}", tile.number);
            }
        }
    }
}

//--------------------------------------
struct Selection {
    hand1: Vec<u8>,
    hand2: Vec<u8>,
    count:u8
}

impl Selection {
    fn new() -> Self {
        Selection {
            hand1:Vec::new(),
            hand2:Vec::new(),
            count:0
        }
    }

    fn reset(&mut self) {
        self.hand1 =  vec![0; MAX_SEL_OK];
        self.hand2 =  vec![0; MAX_SEL_OK];
        self.count = 0;
    }

    fn add(&mut self, d1:u8, d2:u8) {
        self.hand1[self.count as usize] = d1;
        self.hand2[self.count as usize] = d2;
        self.count += 1;
    }

    fn prompt_print(&self) {
        print!("\n  Choose any tiles.");
        for i in 0.. MAX_SEL_OK {
            let p1 = self.hand1[i];
            let p2 = self.hand2[i];
            if p1 == 0 { continue;  }
            print!("  ({}", p1);
            if p2 > 0 {  print!(",{}", p2);  }
            print!(")")
        }
        print!{"  ? "};
    }

    /*
    fn debug_print(&self) {
        print!("sel_ok1 = ");
        for i in 0.. MAX_SEL_OK {  print!(" {}", self.hand1[i]);  }
        println!(" ");
        print!("sel_ok2 = ");
        for i in 0.. MAX_SEL_OK {  print!(" {}", self.hand2[i]);  }
        println!(" ");
        println!("cnt_sel_ok = {}", self.count);

    }
    */
}



//------------------------------------------------------------------------------
//--------------------------------------
struct PlayField {
    phase: Phase,
    dice: Dice,
    tiles: TileBoard,
    selection: Selection,
    score: i32,
    best_score: i32,
    lucky: i32,
}

impl PlayField {
    fn new() -> Self {
        PlayField {
            phase: Phase::Ini,
            dice: Dice::new(),
            tiles:TileBoard::new(),
            selection:Selection::new(),
            score:0,
            best_score:0,
            lucky:0,
        }
    }    

    fn best_reset(&mut self) {
        self.best_score = INI_BEST;
    }

    fn best_check(&mut self) {
        if self.score > self.best_score {
            println!("  New Record !!");
            self.best_score = self.score;
        }
    }

    fn score_reset(&mut self) {
        self.score = 0;
    }

    fn score_add(&mut self, _vol:i32) {
        self.score += _vol;
    }

    fn score_print(&mut self) {
        println!("SCORE = {}    BEST = {}", self.score, self.best_score);
    }

    fn lucky_reset(&mut self) {
        self.lucky = INI_LUCKY;
    }

    fn lucky_inc(&mut self) {
        if self.lucky < MAX_LUCKY {
            println!("                 add lucky !\n");
            self.lucky += 1;
        }
    }

    fn lucky_dec(&mut self) {
        if self.lucky > 0 {
            println!("                 use lucky.\n");
            self.lucky -= 1;
        }
    }

    fn lucky_check(&mut self) -> i32 {
        self.lucky
    }

    fn lucky_print(&mut self) {
        print!("        ");
        for _ in 0..(self.lucky as usize) {
            print!("*");
        }
        println!(" \n");
    }


}

impl PlayField {
    fn key_wai(&self) -> KeyCode {
        io::stdout().flush().unwrap();
        loop {
            let _r = rand::thread_rng().gen_range(0..100);
            if let Event::Key(event) = read().unwrap() {
                // リピートは無視
                if event.kind == KeyEventKind::Press {
                    match event.code {
                        KeyCode::Char(c) => return KeyCode::Char(c),
                        KeyCode::Enter => return KeyCode::Enter,
                        KeyCode::Esc => return KeyCode::Esc,
                        _ => {}
                    }
                }
            }

        }    
    }
}

impl PlayField {
    //---------------------------------
    fn shell(&mut self) {
       self.best_reset();
       while self.phase != Phase::Halt {
            self.operation();
        }
    }

    //---------------------------------
    fn operation(&mut self) {
        match self.phase {
            Phase::Ini => {
               println!("\n------------------------------\nstart !\n");
               self.dice.clear();  self.tiles.reset();
               self.score_reset();  self.lucky_reset();
               self.phase = Phase::Wai;
            }

            Phase::Wai => {
                let s = self.wait_for_throw();
                if s == State::Continue {  self.phase = Phase::Throw;  return  }
                if s == State::Halt {  self.phase = Phase::Halt;  return  }
            }

            Phase::Throw => {
                self.dice.roll();  self.dice.print();
                self.phase = Phase::Judge;
            }

            Phase::Judge => {
                let s = self.judgement();
                if s == State::Over {  self.phase = Phase::Crush;  return;  }
                if s == State::Pass {  self.phase = Phase::Select;  return;  }
            }

            Phase::Select => {
                let s = self.tile_select();
                if s == State::Continue {  self.phase = Phase::Wai;  return  }
                if s == State::Clear {  self.phase = Phase::Clear;  return  }
                if s == State::Halt {  self.phase = Phase::Halt;  return  }
            }

            Phase::Clear => {
                self.stage_clear();
                self.phase = Phase::Wai;
            }

            Phase::Crush => {
                let s = self.stage_crush();
                if s == State::Over {  self.phase = Phase::Over;  return;  }
                if s == State::Continue {  self.phase = Phase::Wai;  return;  }
            }

            Phase::Over => {
                let s = self.game_over();
                if s == State::Continue {  self.phase = Phase::Ini;  return  }
                if s == State::Halt {  self.phase = Phase::Halt;  return  }
            }

           _ => self.phase = Phase::Halt,
        }
    }

    //---------------------------------
    fn wait_for_throw(&mut self) -> State {
        self.score_print();
        self.tiles.print();  self.lucky_print();
        println!("  Roll the dices!  (Enter key)  ");
        loop {
            let k = self.key_wai();
            match k {
                KeyCode::Esc =>  return State::Halt,
                KeyCode::Enter => break,
                _ => { }
            }
        }
        println!(" \n");
        State::Continue
    }

    //---------------------------------
    fn judgement(&mut self) -> State {
        self.score_add(1);

        // 選択項目クリア
        self.selection.reset();

        // ほけんチェック
        if self.dice.roll.0 == self.dice.roll.1 {
            self.lucky_inc();
            self.score_add(5);
            self.selection.add(self.dice.roll.0, 0);

            // 1のゾロ目はさらにサービス
            if self.dice.roll.0 == 1 {
                self.lucky_inc();
                self.score_add(5);
                println!("           'The One' : add more !");
            }
        }

        // 選択項目の登録
        if self.dice.sum < 10 {
            self.selection.add(self.dice.sum, 0);
        }
        let mut i=1;
        let mut m = self.dice.sum - i;
        while i < m {
            if i < m && m < 10 {
                self.selection.add(i,m);
            }
            i += 1;
            m = self.dice.sum - i;
        }

        // チェック済みタイルとの照合
        //  チェック済みならselection[]をキャンセル
        for i in 0.. MAX_SEL_OK {
            let p = self.selection.hand1[i];
            if p > 0 && p <= MAX_TILE as u8 {
                if self.tiles.ismark(p) {
                   self.selection.hand1[i] = 0;
                   self.selection.hand2[i] = 0;
                }
            }

            let p = self.selection.hand2[i];
            if p > 0 && p <= MAX_TILE as u8 {
                if self.tiles.ismark(p) {
                   self.selection.hand1[i] = 0;
                   self.selection.hand2[i] = 0;
                }
            }
        }

        /////////////////////
        /////////////////////
        // debug
        // self.selection.debug_print();
        /////////////////////
        /////////////////////

        // 選択可能タイルを登録 -> enb_tile[]=true
        self.tiles.set_disable_all();
        let mut cnt = 0;
        for i in 0.. MAX_SEL_OK {
            let p1 = self.selection.hand1[i];
            let p2 = self.selection.hand2[i];
            if p1 == 0 { continue;  }
            cnt += 1;
            self.tiles.set_enable(p1);
            if p2 != 0 { self.tiles.set_enable(p2);  }
       }

        // 可不可判定
        if cnt == 0 {
            State::Over
        } else {
            State::Pass
        }
    }

    //---------------------------------
    fn tile_select(&mut self) -> State {
        // プロンプト
        self.selection.prompt_print();

        // 入力待ち
        let mut select_num: u8 = 0;
        loop {
            let k = self.key_wai();
            match k {
                KeyCode::Esc => return State::Halt,

                KeyCode::Char(c) => {
                    if let Some(digit) = c.to_digit(10) {
                        select_num = digit as u8;
                    }
                }

                _ => { }
            }
            if select_num >= 1 && select_num <= 9 {  break;   }
        }
        println!("{}\n", select_num);

        // 選択チェック
        if self.tiles.ismark(select_num) || !self.tiles.isenable(select_num) {
             println!("again.");  
             self.tiles.print();  self.lucky_print();  self.dice.print();
             return State::Busy;  
        }

        // ペアを探す
        let final_select1 = select_num;    let mut final_select2: u8 = 0; 
        for i in 0.. MAX_SEL_OK {
            let p1 = self.selection.hand1[i];
            let p2 = self.selection.hand2[i];
            if final_select1 == p1 {
                if p2 > 0 { final_select2 = p2; break; }
            }
            if final_select1 == p2 {
                if p1 > 0 { final_select2 = p1; break; }
            }
        }

        // タイルを閉じる
        self.tiles.setmark(final_select1);
        print!("  close {}", final_select1);
        self.score_add(10);    // スコア加算
        if final_select2 > 0 {
            self.tiles.setmark(final_select2);
            print!(" and {}", final_select2);
            self.score_add(10);    // スコア加算
        }
        println!(" \n");

        // クリアチェック
        if self.tiles.check_all_marked() {
            State::Clear
        } else {
            State::Continue
        }
    }

    //---------------------------------
    fn stage_clear(&mut self) {
        println!(" \n");
        println!("  Parfect !  Clear all tiles.\n\n");
        self.score_add(100);      // スコア加算
        self.lucky_inc();               // ほけん追加
        self.tiles.reset();
    }

    //---------------------------------
    fn stage_crush(&mut self) -> State {
        println!("\n  oh no...");
        if self.lucky_check() == 0 {  return State::Over;  }

        // ほけん使う
        self.lucky_dec();
        println!(" ");
        State::Continue
    }

    //---------------------------------
    fn game_over(&mut self) -> State {
        println!("  -- Game Over --\n");
        self.best_check();
        self.score_print();

        println!("\n    (any key)  ");
        let k = self.key_wai();
        if k == KeyCode::Esc {  return State::Halt;  }
        State::Continue
    }

}





//------------------------------------------------------------------------------
//--------------------------------------
fn main() {
    println!("\n\n{}", STR_HELLO);
    
    let mut play = PlayField::new();
    play.shell();

    println!("\n\nok.\n");
}

//------------------------------------------------------------------------------
